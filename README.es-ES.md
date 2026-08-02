# DC-SatMVS

<div align="center">
  <img width="1600", src="./TLC.jpg">
</div>

La implementación oficial de "Estimación de profundidad superficial a partir de imágenes satelitales multi-vista con estereografía usando red de contraste de distribución". Los resultados experimentales están disponibles <a href="https://github.com/ZYangChen/Conv-fusion-Transformer-with-Distribution-Contrast-Loss/releases/tag/result">aquí</a>.

> Surface Depth Estimation from Multi-view Stereo Satellite Images with Distribution Contrast Network<br>
> [Ziyang Chen](https://zyangchen.github.io/), [Wenting Li](https://www.gzcc.edu.cn/jsjyxxgcxy/contents/3205/3569.html)✱, [Zhongwei Cui](https://tongzhan.gznc.edu.cn/info/1015/3622.htm), [Yongjun Zhang](https://orcid.org/0000-0002-7534-1219)✱ <br>
> IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing 2024 <br>
> Contáctenos: ziyangchen2000@gmail.com; 201520274@gzcc.edu.cn✱; zyj6667@126.com✱ <br>
> <a href="https://zyangchen.github.io/manuscript/Surface_Depth_Estimation_from_Multi-view_Stereo_Satellite_Images_with_Distribution_Contrast_Network.pdf" target='_blank'><img src="https://img.shields.io/badge/Paper-PDF-f5cac3?logo=adobeacrobatreader&logoColor=red"/></a>&nbsp;	


## Zoológico de modelos
|  Conjunto de datos  | Peso  |  Condición  |
  :----:  | :----:  |:----:  |
| WHU-TLC  | <a href="https://drive.google.com/file/d/1HI8O6bIryDD3NFtjGt3Mb5qVMQRyX73j/view?usp=sharing">46.7MB</a> |1 * NIVIDA A6000 |
| DTU  | <a href="https://drive.google.com/file/d/1r_Z0XwlifPCvyILHwFIhndeRvh8ek701/view?usp=drive_link">177MB</a> |4 * NIVIDA T4 |

Debido a las grandes diferencias en los conjuntos de datos, utilizamos diferentes métodos de procesamiento de datos y diferentes métodos de deformación, lo que lleva a que la versión completa del código sea ligeramente diferente al aplicar nuestro método a los dos conjuntos de datos mencionados. Sin embargo, es importante destacar que el diseño central de nuestro código es consistente.

## Preparación de datos
Para evaluar/entrenar este método, necesitará descargar los conjuntos de datos requeridos. 
* [WHU-TLC](https://github.com/WHU-GPCV/SatMVS/blob/main/WHU_TLC/readme.md) Por favor cambie "open_dataset" a "open_dataset_rpc".
* [DTU (datos de entrenamiento)](https://drive.google.com/file/d/1eDjh-_bxKKnEuz5h-HXS7EDJn59clx6V/view)
* [DTU (Depths raw)](https://virutalbuy-public.oss-cn-hangzhou.aliyuncs.com/share/cascade-stereo/CasMVSNet/dtu_data/dtu_train_hr/Depths_raw.zip)
* [DTU (datos de prueba)](https://drive.google.com/file/d/1rX0EXlUL4prRxrRu2DgLJv2j7-tpUD4D/view?usp=sharing)

Por defecto `dataset_root` en `train.py`, buscaremos los conjuntos de datos en estas ubicaciones. Puede crear enlaces simbólicos hacia donde se descargaron los conjuntos de datos en la carpeta `data`

```Shell
├── data
    ├── TLC
        ├── Open
        ├── open_dataset_pinhole
        ├── open_dataset_rpc
    ├── DTU
        ├── mvs_training
            ├── Cameras
            ├── Depths
            ├── Depths_raw
            ├── Rectified
        ├── dtu_test
```

## Preparación del entorno
```Shell
conda create -n DCSat python=3.7
conda activate DCSat
wget -c https://www.sqlite.org/2021/sqlite-autoconf-3340100.tar.gz
tar -xvf sqlite-autoconf-3340100.tar.gz
cd sqlite-autoconf-3340100
vim sqlite3.c
```
Agregar macros bajo "include"
```Shell
#define SQLITE_CORE 1
#define SQLITE_AMALGAMATION 1
#ifndef SQLITE_PRIVATE
# define SQLITE_PRIVATE static
#endif
#define SQLITE_ENABLE_COLUMN_METADATA 1        //Por favor prestar atención a esta línea
 
/************** Begin file ctime.c *******************************************/
/*
```
recompilar
```Shell
./configure
make
sudo make uninstall
sudo make install
#Verificar que la instalación fue exitosa
sqlite3 --version
```
Descargar el código fuente de proj (versión 6.3.2), descomprimirlo y compilar e instalarlo
```Shell
proj-5.2.0
wget https://download.osgeo.org/proj/proj-6.3.2.tar.gz
tar -zxvf proj-6.3.2.tar.gz
#Ir al directorio y compilar
cd proj-6.3.2
./configure
make
make install
ldconfig
proj --version
```
Descargar geos (versión 3.8.1), descomprimirlo, compilar e instalarlo.
```Shell
wget http://download.osgeo.org/geos/geos-3.8.1.tar.bz2
tar -jxvf geos-3.8.1.tar.bz2
cd geos-3.8.1
./configure
make
make install 
ldconfig
geos-config --version
```
gdal(2.4.2)
```Shell
pip install setuptools==57.5.0
sudo add-apt-repository ppa:ubuntugis && sudo apt update
sudo apt install gdal-bin
gdalinfo --version  # Supongamos que la salida es 2.4.2
```
```Shell
pip install gdal==2.4.2.*
```
o
```Shell
wget -c http://download.osgeo.org/gdal/2.4.2/gdal-2.4.2.tar.gz
tar -zxvf gdal-2.4.2.tar.gz
cd /gdal-2.4.2/swig/python/
python setup.py build
python setup.py install
```
```Shell
python
from osgeo import gdal
```
```Shell
pip install torch==1.7.1+cu110 torchvision==0.8.2+cu110 torchaudio==0.7.2 -f https://download.pytorch.org/whl/torch_stable.html
pip install tensorboardX
pip install matplotlib
pip install opencv-python
pip install imageio
```

## Entrenamiento

Entrenar en el conjunto de datos WHU-TLC usando deformación RPC:

`python train.py --mode="train" --model="red" --geo_model="rpc" --dataset_root=[Su raíz del conjunto de datos] --batch_size=1 --min_interval=[GSD(resolución de la imagen)] --gpu_id="0"`

Entrenar en el conjunto de datos WHU-TLC usando deformación mediante homografía:

`python train.py --mode="train" --model="red" --geo_model="pinhole" --dataset_root=[Su raíz del conjunto de datos] --batch_size=1 --min_interval=[GSD(resolución de la imagen)] --gpu_id="0"`

### Predicción
Si desea predecir su propio conjunto de datos, primero necesita organizar su conjunto de datos en una carpeta similar al conjunto de datos WHU-TLC. Luego ejecutar:

`python predict.py --model="red" --geo_model="rpc" --dataset_root=[Su conjunto de datos] --loadckpt=[Un punto de control]`

## Reconocimientos
<ul>
<li>Este proyecto se inspira en el código de <strong><a href="https://github.com/WHU-GPCV/SatMVS">SatMVS</a></strong>. Agradecemos a los autores originales por sus excelentes trabajos!</li>
</ul>

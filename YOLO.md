# YOLO v3 Object Detection Model

### 초기 설정
* github url : https://github.com/AlexeyAB/darknet

* 빌드 방법 : https://go-programming.tistory.com/158

* yoloMark 사용법 및 cfg파일 설명 
    * https://ctkim.tistory.com/82
    * https://reyrei.tistory.com/20
    * cfg파일 설명:  https://eehoeskrap.tistory.com/370?category=705416

* 명령어 정리 : https://murra.tistory.com/18?category=693207

* colab에서 학습하는 방법 https://hanryang1125.tistory.com/17
   1. cuda 랑 cudnn은 할 필요없고 make파일 수정은 파일 직접 열어서 하기

### YOLO Pytorch로 구현하는 과정???
* yolo에 대한 설명 및 변환과정?  https://wingnim.tistory.com/56?category=771808
    * 위에 블로그에서 참조한 외국 블로그 : https://blog.paperspace.com/tag/series-yolo/

### YOLO 데이터셋 관련
* 일본음식에 대한 데이터셋으로 학습하는 과정 : https://eungbean.github.io/2018/11/07/yolo-for-realtime-food-recognition/
* IEEE에서 제공하는 이미지 셋 <br>
  https://ieee-dataport.org/open-access/foodd-food-detection-dataset-calorie-measurement-using-food-images#files

### 이미지 전처리 관련 ( roboflow라는 사이트에서 뭘 많이 해줌 ) 
* 학습 잘 시키는 방법 : https://ichi.pro/ko/yolov4-deo-na-eun-model-eul-guchughagiwihan-10-gaji-jeonsul-83865789408934
* 전처리 종류:  https://blog.roboflow.com/yolov4-data-augmentation/
* 그레이스케일 이유 : https://stackoverflow.com/questions/12752168/why-we-should-use-gray-scale-for-image-processing
* 히스토그램 방법의 장단점
<br>
https://velog.io/@oosiz/HE-AHE-CLAHE-%EB%B9%84%EA%B5%90%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%A0%84%EC%B2%98%EB%A6%AC-%EA%B8%B0%EB%B2%95-Contrast-%EC%A1%B0%EC%A0%95

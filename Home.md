VitconMQTT는 Arduino 장치에서 Vitcon WIFI-LINK를 사용하여 MQTT 서비스를 사용하기 위한 라이브러리이다.

## Compatibility
오직 AVR MCU를 사용하는 Arduino 기기에서만 정상적인 작동을 보장한다. 다른 기기 혹은 다른 MCU를 사용하는 Arduino 기기에서의 작동은 보장할 수 없다.

# Installing
Arduino sketch의 Library Manager에서 VitconMQTT를 검색하여 설치 하거나, Release 파일을 다운받아 Arduino library 폴더에 압축을 해제하는 것으로 라이브러리 설치가 완료된다.

일반적인 Arudino library 폴더 위치는

    C:\Users\(사용자 계정명)\Documents\Arduino\libraries\

git 커맨드 명령어를 사용하고자 한다면

    git clone https://github.com/vitcon-iot/VitconMQTT.git

로 VitconIOT 저장소 전체를 불러올 수 있다.

만일 Arduino sketch가 실행되어 있는 상태에서 라이브러리를 폴더에 직접 추가하였다면 Arduino sketch를 재시작하거나 Library Manager를 한번 실행 하여야 정상적으로 사용할 수 있다.

## Modules
VitconIOT는 두 가지의 모듈로 구성된다.
* VitconMQTTComm
* VitconMQTTItem

VitconMQTTItem모듈은 publish할 MQTT topic과 data의 정의이며 VitconMQTTComm 모듈은 Vitcon WIFI-LINK와에 통신을 담당하는 모듈이다.

## How to use
Arduino sketch에서 Vitcon IoT 서버와의 통신을 진행하기 위해서는 먼저 VitconMQTTComm 헤더를 include하고 vitcon namespace를 사용하도록 선언한다.

    #include "VitconMQTTComm.h"
    using namespace vitcon;

다음은 아이템 개수를 선언한다.

    #define ITEMCOUNT 4
    or
    const int ITEMCOUNT 4

아이템 개수 지정이 끝났다면 publish할 아이템들을 선언한다. 아이템 선언 시에는 인자로 topic명을 입력해야 한다.

    MQTTItem Analog0("A0");
    MQTTItem Analog1("A1");
    MQTTItem Analog2("A2");
    MQTTItem Analog3("A3");

Publish할 아이템의 선언이 끝났다면 아이템들의 집합이 될 배열을 선언해서 아이템들을 하나의 배열로 관리한다.

    MQTTItem *Items[ITEMCOUNT] = { &Analog0, &Analog1, &Analog2, &Analog3 };

MQTTComm 클래스를 선언한다. MQTTComm은 아이템 정보, 개수와 Serial port 하나를 인자로 받으며 입력한 정보를 바탕으로 WIFI-LINK에 데이터를 전송하게 된다. 해당 Serial port에는 WIFI-LINK가 연결되어 있어야 한다.

    MQTTComm comm(&Serial, Items, ITEMCOUNT);

만일 topic을 subscribe하고 싶다면 callback 함수를 선언해야한다. Subscribe callback함수는 문자열 두개를 인자로 받아야 한다.

    void Subscribe(const char* topic, const char* data)
    {
        String gettopic = String(topic);
        String getdata = String(data);
        ...
    }

setup함수에서 클래스 초기화 및 Subscribe callback함수를 설정한다.

    void setup() 
    {
       comm.Init();
       comm.SetSubscribe(Subscribe);
    }

loop함수에서 아이템에 어떤 데이터를 보낼 것인지 정할 수 있다.

    void loop()
    {
        Analog0.Set(analogRead(A0));
    }

프로세스가 지속적으로 실행되도록 하기 위해 loop함수에 `comm.Run();` 를 추가한다

    void loop()
    {
        Analog0.Set(analogRead(A0));
        comm.Run();
    }

## Examples
이 항목에서는 VitconMQTT 라이브러리에 포함된 예제에 대해 알아볼 수 있다.
* [MQTT_basic](https://github.com/vitcon-iot/VitconMQTT/blob/master/examples/MQTT_basic/MQTT_basic.ino)
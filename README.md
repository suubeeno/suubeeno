<p align="center">
  <img src="assets/header.svg" width="100%" alt="조수빈 Subin Cho — 납땜부터 ROS2까지 직접 만드는 임베디드 개발자" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SSAFY_15기-임베디드_트랙-2C5A4A?style=flat-square&labelColor=0D1311" />
  <img src="https://img.shields.io/badge/한화비전-VEDA_수료-2C5A4A?style=flat-square&labelColor=0D1311" />
  <img src="https://img.shields.io/badge/수상-3회-5EEAD4?style=flat-square&labelColor=0D1311" />
</p>

<br/>

### 👋 About

**하드웨어가 어떻게 동작하는지 이해하고, 그걸 소프트웨어 구조로 옮기는 개발자입니다.**

센서 스틱의 펌웨어부터 STM32 FreeRTOS 제어, Jetson 위의 ROS2 자율주행까지, 보드 하나에서 끝나지 않고 **여러 장치가 하나의 시스템으로 동작하게 만드는 일**을 해왔습니다. 문제가 생기면 배선, 신호, 드라이버, 통신 순서로 한 층씩 나눠서 원인을 찾습니다.

<br/>

### 🚀 Featured Projects

<table>
  <tr>
    <td width="300" align="center">
      <a href="https://github.com/suubeeno/ssaplash-imu-air-drum"><img src="https://github.com/suubeeno/ssaplash-imu-air-drum/raw/main/Docs/images/hardware.png" width="280" alt="SSAPLASH"/></a>
    </td>
    <td>
      <h4>🥁 <a href="https://github.com/suubeeno/ssaplash-imu-air-drum">SSAPLASH</a> · IMU 에어드럼</h4>
      IMU 센서 스틱으로 허공을 치면 드럼 소리가 나는 웹 서비스<br/>
      6인 팀 · 8주 · <b>담당: 스틱 · 페달 · 동글 하드웨어와 펌웨어 전체</b><br/>
      🏆 <b>최우수 프로젝트 · 전시 발표 전국 1등</b><br/><br/>
      <code>nRF52840</code> <code>Arduino(C/C++)</code> <code>IMU</code> <code>BLE</code>
    </td>
  </tr>
  <tr>
    <td width="300" align="center">
      <a href="https://github.com/suubeeno/rookie-robot-arm"><img src="https://github.com/suubeeno/rookie-robot-arm/raw/main/assets/real_arm.gif" width="280" alt="ROOKIE"/></a>
    </td>
    <td>
      <h4>🦾 <a href="https://github.com/suubeeno/rookie-robot-arm">ROOKIE</a> · Task Recipe 로봇팔</h4>
      한 번 시범을 보이면 작업을 레시피로 등록해 로봇팔이 재현하는 Physical AI 시스템<br/>
      6인 팀 · 7주 · <b>담당: 팀장 · PM(요구사항 명세 112개) · 프론트엔드 통신</b><br/>
      🏆 <b>우수 프로젝트 선정 · FLY ASIA 2026 부스 전시</b><br/><br/>
      <code>Jira</code> <code>React</code> <code>TypeScript</code> <code>WebSocket</code> <code>Playwright</code>
    </td>
  </tr>
  <tr>
    <td width="300" align="center">
      <a href="https://github.com/suubeeno/mysil-companion-robot"><img src="https://github.com/suubeeno/mysil-companion-robot/raw/main/assets/drive.gif" width="280" alt="마실"/></a>
    </td>
    <td>
      <h4>🐻 <a href="https://github.com/suubeeno/mysil-companion-robot">마실 (Mysil)</a> · 분리형 AI 반려 로봇</h4>
      집 안에서는 마중 나오고, 밖에서는 분리된 펫이 산책을 함께하는 반려 로봇<br/>
      6인 팀 · 6주 · <b>담당: 팀장 · PM · Jetson 자율주행 · 비전/음성 AI · 모터 제어</b><br/><br/>
      <code>ROS2</code> <code>Nav2</code> <code>SLAM</code> <code>Jetson</code> <code>YOLOv8</code> <code>MQTT</code>
    </td>
  </tr>
</table>

<details>
<summary><b>📂 그 밖의 프로젝트</b></summary>

<br/>

#### 🚑 긴급차량 회피 군집 RC카 · SSAFY
4인 팀 · 4주 · **담당: STM32 차량 펌웨어 · CAN · 회피 판단 AI** · 🏆 **최우수 프로젝트**
- STM32 FreeRTOS 4-태스크 펌웨어와 RPi4 ↔ STM32 CAN 프로토콜 설계
- CAN 시작 후 태스크가 멈추던 문제: 스케줄러 시작 전에 CAN을 켜서 HAL tick 기반 타임아웃이 끝나지 않던 것 → 초기화 순서를 바꿔 해결
- 사이렌 FFT와 YOLO 비전 결과를 합쳐 회피 여부를 정하는 판단 로직 구현

`STM32` `FreeRTOS` `CAN` `Raspberry Pi` `YOLO` `MQTT`

#### 🌱 [SmartFarm](https://github.com/LoGuzo/SmartFarm) · 한화비전 VEDA
**담당: STM32 펌웨어 · Qt 모니터링 프로그램**
- 출력 방식이 다른 센서 3종(PWM 입력 캡처, I2C, 디지털)을 STM32에 통합
- UART 프레임이 어긋나던 문제를 종단 문자 프레이밍, 링 버퍼, ACK/NACK으로 해결

`STM32` `C` `UART` `I2C` `Qt`

</details>

<br/>

### 🛠️ Tech Stack

**Embedded · Firmware**&nbsp;
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" />
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" />
<img src="https://img.shields.io/badge/FreeRTOS-5BBF4A?style=flat-square" />
<img src="https://img.shields.io/badge/nRF52840-00A9CE?style=flat-square&logo=nordicsemiconductor&logoColor=white" />
<img src="https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white" />
<img src="https://img.shields.io/badge/Verilog-555555?style=flat-square" />

**Board · Interface**&nbsp;
<img src="https://img.shields.io/badge/Jetson_Orin_Nano-76B900?style=flat-square&logo=nvidia&logoColor=white" />
<img src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" />
<img src="https://img.shields.io/badge/CAN-2C5A4A?style=flat-square" />
<img src="https://img.shields.io/badge/UART_·_I2C_·_PWM-2C5A4A?style=flat-square" />
<img src="https://img.shields.io/badge/Bluetooth_LE-0082FC?style=flat-square&logo=bluetooth&logoColor=white" />
<img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" />

**Robotics · AI**&nbsp;
<img src="https://img.shields.io/badge/ROS2-22314E?style=flat-square&logo=ros&logoColor=white" />
<img src="https://img.shields.io/badge/Nav2_·_SLAM-22314E?style=flat-square&logo=ros&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/YOLOv8-111F68?style=flat-square&logo=yolo&logoColor=white" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white" />

**Tools**&nbsp;
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" />
<img src="https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white" />
<img src="https://img.shields.io/badge/Fusion_360-F58220?style=flat-square&logo=autodesk&logoColor=white" />

<br/>

### 🏆 Awards

| | |
|:--|:--|
| **최우수 프로젝트 · 전시 발표 전국 1등** | SSAPLASH · SSAFY 자율 프로젝트 · 2026.11 |
| **우수 프로젝트 · FLY ASIA 2026 전시** | ROOKIE · SSAFY 특화 프로젝트 · 2026.10 |
| **최우수 프로젝트** | 긴급차량 회피 군집 RC카 · SSAFY |

<br/>

### 🎓 Education

| | |
|:--|:--|
| **SSAFY 15기** 임베디드 트랙 | `2026.01 –` |
| **한화비전 VEDA** (Vision's Edge Device Academy) | `2025.03 – 2025.08` |

<br/>

<p align="center">
  <img width="100%" src="https://streak-stats.demolab.com?user=suubeeno&hide_border=true&card_width=900&background=0D1311&ring=5EEAD4&fire=5EEAD4&currStreakNum=F2F7F5&sideNums=F2F7F5&currStreakLabel=5EEAD4&sideLabels=8FB3A6&dates=6E8F84&stroke=2C5A4A" />
</p>

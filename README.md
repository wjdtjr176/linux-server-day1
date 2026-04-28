# Day 1 - Ubuntu Server Setup

## 1. 목표
Ubuntu 서버를 설치하고 SSH 원격 접속이 가능한 환경을 구성한다.

---

## 2. 진행 과정

### 1) Ubuntu 서버 실행 및 로그인
- VirtualBox에서 Ubuntu Server 실행
- 계정 생성 후 로그인 완료

### 2) 네트워크 확인
```bash
ip a
```
- 서버 IP 주소 확인

### 3) 시스템 업데이트
```bash
sudo apt update
sudo apt upgrade -y
```

### 4) SSH 설치 및 실행
```bash
sudo apt install openssh-server -y
sudo systemctl start ssh
```

### 5) SSH 상태 확인
```bash
systemctl status ssh
```
- active (running) 확인

### 6) 포트 확인
```bash
sudo ss -ntlp
```

---

## 3. 결과
- Ubuntu 서버 구축 완료
- SSH 서비스 정상 실행
- 원격 접속 가능한 서버 환경 구성 완료

## 배운점
- Linux 서버는 GUI 없이 CLI 기반으로 운영됨
- SSH를 통해 원격 서버 접속 구조 이해
- 서비스 상태(systemctl)와 포트(ss) 개념 학습

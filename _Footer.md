
## **💾디렉터리 관련**

### cd

- cd [디렉토리명] : 디렉토리 변경
cd : cd 만 입력할 경우 바로 home 디렉토리로 이동이 가능
/ : 절대 경로
./ : 현재 위치 (생략 가능)
../ : 현재 위치 상위
~/ : home 위치 기준 
- :  이전 경로

### pwd

- pwd : (print working directory) 현재 자신이 위치하고 있는 작업 디렉토리를 알 수 있음

### ls

- ls : 디렉토리 내용을 알 수 있음 (가로방향으로 출력)
ls -l : 구체적인 정보가 출력 (세로방향으로 출력)
ls -al : 숨겨진 파일 모두 출력, 파일 이름이 .(마침표)로 시작하면 숨김파일이라는 의미
ls -S : 파일 크기순으로 정렬 (용량이 높은 파일부터, S는 대문자)
ls -r : ls가 정렬하는 순서에서 반대로 정렬, ls와 노출되는 순서가 거꾸로
ls -R : 하위 디렉토리의 파일까지 출력
ls g*.txt : 특정 이름을 검색해서 조회하여 출력

### ll

- ll  ([https://gocoder.tistory.com/1797](https://gocoder.tistory.com/1797)) : 파일 조회 방법 (ls -l -a 과 같은 결과)
    - 출력 되는 정보 이해
        
        ![Untitled](%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%8B%E1%85%B3%E1%86%B7%209e71158242cc4a0ca20aa16f0ad59872/Untitled.png)
        
    - [권한] [포함된 파일 수] [소유자계정] [그룹계정] [파일크기byte] [생성시간/최종수정시간] [파일명]
    
    [권한(r,w,x) 개념 이해 ](https://www.notion.so/r-w-x-76fac3259e0c451f8896acea47a52dd0)
    

### mkdir

- mkdir [디렉토리명] : 새 디렉토리 생성
-p : 상위 경로의 디렉토리가 없을 경우 함께 생성
-m : unmask 값을 무시하고 지정한 권한으로 생성
-v : 디렉토리 생성 결과 출력

### touch

- touch [파일명] : 새 파일 생성
vi [파일명] : vi환경에서 새 파일 생성

### rm

- rm
rm -r [디렉토리명] : 디렉토리 삭제
rm -f [filename] : 파일명 삭제

### du

- du : 디렉터리 별로 디스크 사용량을 알려주는 명령어
- 디스크에서 파일이 잡고 있는 블럭을 의미
(**df가 시스템 전체의 디스크 공간을 확인**하는 명령어라면, **du는 특정 디렉토리를 기준**으로 디스크 사용량을 확인한다.)
 ([https://jhnyang.tistory.com/301](https://jhnyang.tistory.com/301))

## **📚파일 관련**

### chmod

- chmod : 파일과 디렉토리의 권한을 바꿈
    
    chown [user]  : [group] [target] : 파일 출력 정보에서 소유자계정, 그룹계정을 변경할 수 있음 (루트 권한 필요!!)
    sudo chown [user]  : [group] [target]
    

### cp

- cp : (copy) 파일과 디렉토리 복사
cp [source] [destination] : 파일 복사
cp -R [srcdir] [destdir] : 디렉토리 복사

### mv

- mv [source] [destination] : (move)
mv [현파일명] [new파일명] : 파일이름/디렉토리이름 변경

### ln

- ln : 링크 생성 명령어
ln -s [source] [target] : 소프트링크 
ln [source] [target] :
소프트링크(디렉토리) 삭제하기 : rm -r [디렉토리] (단, 뒤에 /빼기!, -r 옵션 주면 파일 다 날아갈 수 있음.. 주의 )

### cat

- cat [source] : (concatenate) 파일의 모든 내용을 표준 출력(standard output)에 출력할 수 있음, 즉 **파일**(들)을 **순서**대로 읽고 그 내용을 읽은 순서대로 표준 출력에 쓰는 명령
- cat [filename] | more :  이렇게 “|” (pipe)를 넣고 more을 쓰면 긴 파일도 볼 수 있음
- cat [source] > [target] : 꺽새를 넣어서 target 에 source의 복사가 가능
- cat [source] >> [target] : 꺽새를 두 번 넣어서 target 기존 내용의 마지막에 source 복사가 가능

### touch

- touch [filename] : 빈 파일 생성

### echo

- echo :  화면에 텍스트나 문자열 출력, 간단한 파일 생성 가능, 쉘 프로그램 수행 중간에 현재 진행상황을 화면이나 파일로 출력할 수 있음 ([https://jjeongil.tistory.com/997](https://jjeongil.tistory.com/997))

### tail

- tail [filename] : 마지막에서 몇 라인만 출력
tail -f [filename] : 마지막에 데이터 추가와 동시에 출력 
(로그 실시간으로 확인할때 많이 사용하는 명령어)

### head

- head [filename] : 맨 앞에서 몇 라인만 출력

### less

- less [filename] : 파일을 열고 내용을 볼 수 있는 텍스트 뷰어 기능
파일에 출력하는 메모리만 읽고 업로드 되므로 자원을 아낄 수 있음
(vi로 파일을 열면 메모리나 네트워크 트래픽이 파일 크기만큼 발생함)

### more

- more [파일명] : 파일을 읽어 화면에 화면 단위로 끊어 출력하는 명령어

### find

- find [경로] [조건] [target] : 찾고자하는 target 찾기 (루트 권한 필요시 맨 앞 sudo)
EX) find . -name [filename] : 현재 경로 기준(.) 파일 이름 중에(-name) [filename] 검색
검색 조건이 매우 많아서 비추(최근 변경된 파일, 생성 시간 기준, 파일 크기, 링크 파일 여부, inode 번호, user/group 권한별, 파일유형, 파일이름)
    - exec옵션 : find 명령어로 찾은 결과 대상에 대하여 원하는 명령어를 적용 시킬 수 있게 해준다.
    exec 명령어 {} \;
    - { } : find로 찾은 파일들
    - \; -exec 옵션 내용의 끝

### grep

- grep [문자열] [filename] : 문자열이 들어있는 파일들을 검색할 수 있음 (filename에는 *.log 처럼 형식 지정) ([https://coding-factory.tistory.com/802](https://coding-factory.tistory.com/802))
grep -H [문자열] [filename] : 어떤 파일인지 목록 출력까지 해줌 (띄어쓰기 고려X검색 )
grep -Hw [문자열] [filename] : 어떤 파일인지 목록 출력까지 해줌 (띄어쓰기 고려O검색 ) grep -v [문자열][filename] : 특정 문자열을 제외한 내용  찾아보기

### sed

- sed : 원본 손상 없이 뭔가 해줌 …
    - 특정 범위만큼 파일 내용 출력
    - 특정 단어로 시작하는 행들만 추출하기
    - 파일에서 공백으로 이루어지거나 빈 줄 제거하기
    
    [Sed 명령어 자주 쓰는 케이스 정리](https://www.notion.so/Sed-1256c129570f4cd5889bceddb31ccae3)
    

### curl

- curl : 명령행 기반 웹 요청 도구, 특히 REST 애플리케이션을 개발 테스트 시 유용하게 사용 가능 ([https://jjeongil.tistory.com/1313](https://jjeongil.tistory.com/1313))

### diff

- diff : 파일 또는 디렉토리를 비교해서 공통점과 차이점을 확인할 때 사용 ([https://m.blog.naver.com/wideeyed/221743877557](https://m.blog.naver.com/wideeyed/221743877557))

### sort

- sort : 사용자가 **지정한 파일의 내용을 정렬**하거나 **정렬된 파일의 내용을 병합**할 때 사용한다. ([https://jaynamm.tistory.com/entry/리눅스-sort-명령어](https://jaynamm.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4-sort-%EB%AA%85%EB%A0%B9%EC%96%B4))

### wc

- wc : (word count) 사용자가 지정한 파일의 행, 단어, 문자수를 세는 프로그램

### tr

- tr [옵션] [문자열1] [문자열2] : 지정한 문자를 변환하거나 삭제.
-d : 문자열1에서 지정한 문자를 삭제
-s : 문자열2에서 반복되는  문자를 삭제
-t : 문자열1을 문자열2의 길이로 자름

## 🌏네트워크 관련
**(* if : interface)**

### ifconfig

- ifconfig : 활성화된 인터페이스의 세부 사항을 표시

### ping

- ping [domain / ip] : 네트워크 상태 확인하는 명령어
출력 정보 중 time 은 왕복되는 시간값을 의미

### route

- route : 라우팅 테이블 확인/추가/삭제
           활성화 되어 있는 네트워크 인터페이스를 통한 정적
           (static) 라우터 설정 가능
- Destination : 목적지
- GateWay : 외부로 나가기 위한 게이트 웨이 주소
- Genmask : 목적지 넷마스크 주소
- Iface : 사용할 네트워크 인터페이스 (해당 정보는 아래 명령어를 통해 확인 가능)

### netstat

- netstat : 네트워크 연결상태, 라우팅테이블, 인터페이스 상태 등을 보여주는 명령어

### ifup

- ifup [인터페이스] : 지정한 네트워크 인터페이스를 활성화

### ifdown

- ifdown [인터페이스] : 지정한 네트워크 인터페이스를 비활성화

### arp

- arp : 연결하려는 시스템의 MAC 주소를 확인한다.
    - 옵션
    
    | -v | ARP 상태출력 |
    | --- | --- |
    | -t (type) | ARP 캐시에 올라와있는 타입 검색 |
    | -a [host] | 지정한 호스트 내용 출력 |
    | -d [host] | 지정한 호스트를 목록에서 삭제 |
    | -s  | 호스트의 하드웨어 주소. 즉, MAC 주소를 추가 |
    | -f (file) | 파일에 있는 목록을 추가 |

### ethool

- ethtool : 네트워크 인터페이스의 하드웨어적인 설정값을 확인하거나 변경할 수 있는 명령어
    - `ethtool [옵션] [인터페이스명] [파라미터]`
    
    > [https://lasthackers.com/ethtool-옵션-정리작성중/](https://lasthackers.com/ethtool-%EC%98%B5%EC%85%98-%EC%A0%95%EB%A6%AC%EC%9E%91%EC%84%B1%EC%A4%91/)
    > 

### nslookup

- nslookup : 도메인 주소를 ip 주소로 변환해줌

## **🖥프로세스 관련**

### top

- top : 운영 중인 서버의 cpu와 메모리 상태를 확인할 수 있음
주로, 개발 중인 프로그램의 cpu 점유율과 메모리 사용율를 확인하는 데에 사용

### ps

- ps : 현재 리눅스 서버에서 구동 중인 프로세스를 알려주는 명령어
ps -ef : 현재 구동 중인 모~ 든 프로세스 출력
ps -ef | grep [문자열] : 특정 프로세스 이름을 검색해서 잘 동작 중인지 확인할 수 있다.
(* 프로세스 : 메모리에 업로드된 실행 파일)
(* 프로세서 (processor) : cpu
    
    aux : 옵션으로 확인할 수 있는 프로세스 각 필드 정보
    
    - aux와 -ef의 차이
        - ps -e, ps ax : 모든 프로세스를 보여준다.
        - ps -f : 프로세스의 식별 정보를 더 잘 보여줌
            - PPID : 부모 PID

![Untitled](%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%8B%E1%85%B3%E1%86%B7%209e71158242cc4a0ca20aa16f0ad59872/Untitled%201.png)

- **stat 항목
- R (Runable) : 실행 대기 상태
- S (Sleeping) : 수면 상태
- D (inDlskwait) : 입출력을 기다리는 상태
- T (sTopped) : 멈춰 있거나 흔적이 남아있는 상태
- Z (Zombie) : 죽었지만 프로세스에 남아있는 상태 (자원 낭비)**

![Untitled](%E1%84%8C%E1%85%A6%E1%84%86%E1%85%A9%E1%86%A8%20%E1%84%8B%E1%85%A5%E1%86%B9%E1%84%8B%E1%85%B3%E1%86%B7%209e71158242cc4a0ca20aa16f0ad59872/Untitled%202.png)

       프로세스 아이디 : 각 프로세스마다 할당된 유니크 번호 (inode와 유사)
       그 다음 숫자들 : 부모 프로세스의 숫자. 모두 부모 프로세스를 가지고 있다.

### pgrep

- pgrep : ps 명령어와 grep 명령어를 합쳐서 하나의 명령어로 사용해서 원하는 정보를 편하게 출력하는 명령어
**옵션**
    - -c : 조건에 맞는 프로세스 수를 출력

### systemctl

- systemctl : systemd(system daemon)을 관리하는 명령어
📎 [systemd(system daemon) 을 관리하는 systemctl 명령어 사용법](https://www.lesstif.com/system-admin/systemd-system-daemon-systemctl-24445064.html)

### history

- history : 내가 입력한 명령어 이력 확인

### watch

- watch [-d] [-n seconds] [command] : 원하는 명령어의 결과를 원하는 시간 주기로 리프레시하여 결과 보여줌
ex) 자원 사용량 모니터링, 특정 명령어 반복적 입력
**📎 [watch 명령을 이용한 linux 시스템 모니터링](http://sharedit.co.kr/posts/2000)**
ex) 조합 가능!!! watch -d 'w; echo; df -h; echo; free -m'
- w 명령어를 통한 현재 접속자, loadaverage, uptime 확인  
- df 명령을 통한 디스크 사용량   
- free 명령을 통한 memory 사용량

### kill, pkill

- kill, pkill -9 [process.id] : 프로세스 강제 종료 (단 프로세스 권한이 root 거나 본인 계정)

### fg, bf

- fg, bg
fg : 백그라운드로 실행 중인 프로세스를 포그라운드로 전환
bg : 실행중인 프로세스를 백그라운드 모드로 전환

### which

- which [찾을 명령어] : 명령어의 경로를 찾아주는 간단한 커맨드 라인 유틸리티

### alias

- alias [별칭]=’자주 사용하는 명령어나 조합’
Ex) alias watchEx=’watch -d 'w; echo; df -h; echo; free -m'’
- 명령어 `alias`(별칭) 등록
    - `alias 명령어별칭 = ‘명령어’`
    ex) `alias flog='cd /log/myservice/info’`
    - 해제 : `unalias 명령어별칭`

### ldd

- ldd [옵션] [파일명] : (List Dynamic Dependencies) 지정한 프로그램의 라이브러리 의존성을 확인할 때 사용
- ldd -d [파일명] : 존재해야 할 곳에 없는 오브젝트의 위치를 다시 배치하고, 그 결과를 출력
- ldd -r [파일명] : 데이터 오브젝트와 함수를 재배치하고, 오브젝트나 함수 중에 찾지 못한 결과를 출력
- ldd -v [파일명] : 상세 정보를 출력

### ldconfig

- ldconfig [옵션] [라이브러리]
- 공유 라이브러리 관련 정보를 갱신하고 설정하는 명령
- 주로 변경된 /etc/ld.so.conf 파일의 내용을 갱신할 때 사용

### free

- free : 메모리 사용량, 여유량, 캐싱으로 사용되는 메모리가 얼마나 있는지 쉽게 파악할 수 있음
**[-h] :** 사람이 읽기 쉬운 단위로 출력한다.
**[-b | -k | -m | -g] :** 바이트, 키비바이트, 메비바이트, 기비바이트 단위로 출력한다.
**[--tebi | --pebi] :** 테비바이트, 페비바이트 단위로 출력한다.
**[--kilo | --mega | --giga | --tera | --peta] :** 킬로바이트, 메가바이트, 기기바이트, 페타바이트 단위로 출력한다.
**[-w] :** 와이드 모드로 cache와 buffers를 따로 출력한다.
**[-c '반복'] :** 지정한 반복 횟수 만큼 free를 연속해서 실행한다.
**[-s '초'] :** 지정한 초 만큼 딜레이를 두고 지속적으로 실행한다.
**[-t] :** 합계가 계산된 total 컬럼줄을 추가로 출력한다.

### time

- time : 특정 프로그램의 실행 시간을 측정
time ./[실행할 파일명]
출력정보 real : 총 실행시간. 실제 커맨드를 실행하며 걸린 시간
user : user 영역에서 실행된 시간
sys : 커널 영역에서 실행된 시간을 의미

## **🛠시스템 명령어**

### reboot

- reboot : 재부팅
sudo reboot 라고 해야함

### halt

- halt -p
sudo halt -p : 전원 내려버림, root 권한 필요

### df

- df : 리눅스 시스템 전체의 마운트 된 디스크 사용량을 확인
파일 시스템, 디스크 크기, 사용량, 여유공간, 사용률, 마운트지점 순으로 나타낸다.
USB 메모리, SD 카드의 저장공간도 확인이 가능

### w

- w : 현재 리눅스 장비에 접속한 사용자 조회, 계정 정보, ip, 로그인 시간, cpu 사용율, 현재 어떤 작업 중인지 조회
who : 더 간단하게 조회

### su

- su
su - : user에서 root 로
su - $[username] : root 에서 user 로
sudo : 리눅스 시스템의 최고 권력 ex) ip설정, 네트워크 작업, 웹서버, 인증서 설치, rebooting, halt 등등 작업시 루트 권한이 필요
su -l [사용자ID] : 다른 사용자 계정으로 변경할 때

### useradd

- useradd
sudo adduser [사용자ID] : 계정 생성, root 권한이므로 sudo 필요
sudo deluser [사용자ID] : 계정 삭제, root 권한이므로 sudo 필요
(디렉토리도 삭제할 수 있는 명령어가 있긴 함)
📎 CentOS 사용자 관리 [https://devmg.tistory.com/83](https://devmg.tistory.com/83)
sudo userdel [옵션] [사용자ID]
-f : 강제 삭제
-r : 계정 삭제 시 모든 정보 삭제
(계정 삭제시 -rf로 주로 사용)

### passwd

- passwd [username] : 비밀번호 변경

### id

- id : 특정 사용자의 user, group 정보 출력

### date

- date :

### >, >>, | (redirection and pipe)

- >, >>, | : (redirection and pipe) 
>, >> 는 프로그램의 결과나 출력을 파일, 다른 스트림에 전달하거나 남길 때 사용한다.
| 는 프로세스나 실행된 프로그램 결과를 다른 프로그램으로 넘겨줄 때 사용한다. 
> : write or overwrite
>> : append

[파이프에 대해 조금 더 설명](https://www.notion.so/c2ff90397563477c931c23fb6fee5d19)

### ulimit

- ulimit : 프로세스의 자원 한도를 설정하는 명령 (soft한도, hard한도로 나뉨)

### source

- source : 스크립트 파일을 수정한 후에 수정된 값을 바로 적용하기 위해 사용하는 명령어

### set

- set : 환경 변수 설정 및 조회

### export

- export : 쉘 변수를 환경 변수로 변경해주는 명령어

### dd

- dd : 블록 단위로 파일을 복사하거나 파일 변환을 할 수 있는 명령어

### uname

- uname -a : 시스템 정보를 볼 수 있음

### hostname

- hostname : 이 서버의 이름 확인

### tar

- tar  cvfz [filename] [target] : 파일이나 디렉토리(target)를 압축 하여 filename으로 저장
tar cvfz [filename] * : 현재 위치한 파일, 디렉토리 전부 압축할 때
(cvfz에서 c는 create, z는 압축의 의미)
tar xvfz [filename] : 압축 해제
(xnfz에서 x는 extract (해제))

### gzip

- gzip :

### man

- man [궁금한 명령어] : manual 볼 수 있음
man 3 [라이브러리(함수명)] : 어떤 함수를 포함해야 하는지~ 개발자를 위해 알려줌

### clear

- clear

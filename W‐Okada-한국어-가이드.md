---
## NVIDIA 용 다운 받기
---

!!! Nvidia GPU
  24년 06월 29일 [gpu-cuda 1.5.3.18a](https://huggingface.co/wok000/vcclient000/blob/main/MMVCServerSIO_win_onnxgpu-cuda_v.1.5.3.18a.zip)
!!! GPU가 NVIDIA 버전에 표시되지 않는 경우 [NVIDIA Cuda Toolkit drivers](https://developer.nvidia.com/cuda-downloads ) 를 다운로드 하고 설치합니다.   
  117 or 11.7 / 118 or 11.8, version 120+ / 12+ afaik 는 현재 지원되지 않으며 RVC에서도 동일합니다.

** amd cpu 버그 개선버전 b2300 https://github.com/deiteris/voice-changer - [001](https://github.com/deiteris/voice-changer/releases/download/b2300/voice-changer-windows-amd64-cuda.zip.001) , [002](https://github.com/deiteris/voice-changer/releases/download/b2300/voice-changer-windows-amd64-cuda.zip.002) 인텔 13세대 14세대는 해당하지 않습니다.

---
## AMD/INTEL GPU 용 다운 받기
---

!!! AMD 라데온 & INTEL ARC 
  24년 6월 29일 기준 [Version 18a directml](https://huggingface.co/wok000/vcclient000/blob/main/MMVCServerSIO_win_onnxdirectML-cuda_v.1.5.3.18a.zip) 

!!! AMD 라데온 이라면 공식 메인라인 RVC를 사용하고 수동으로 설치하는 이 방법을 적극 권장합니다. [DirectML용 다운받기 ](https://github.com/Blanc-dot/RVC-test/releases), 한 다음 [설치전 참고하세요](https://github.com/Enrop/RVC-test/blob/main/README.md)</br>

** AMD/Intel용 개선버전 - [다운로드](https://github.com/deiteris/voice-changer/releases/download/b2186/voice-changer-windows-amd64-dml.zip)

---
## Mac 용 다운받기
---

!!! MAC (인텔 기반 MAC은 작동되지 않음) 
  24년 6월 29일 기준 [17b Mac 버전](https://huggingface.co/wok000/vcclient000/resolve/main/MMVCServerSIO_mac_onnxcpu-nocuda_v.1.5.3.17b.zip) 

** 24년 6월 29일 현재 2.0.xx 버전이 있습니다. 하지만 사용하지 않습니다. 대부분의 보이스 모델의 경우 RMVPE기반으로 제작되어 있습니다만, 2.0의 경우 RMVPE가 빠져 있어 제대로된 성능이 나오지 않고 있어서 사용을 권장하지 않습니다.


---
## 온라인 호스팅 대안
---
!!! Note Colab/Kaggle
  [Hina Colab Mod](https://colab.research.google.com/github/hinabl/voice-changer-colab/blob/master/Hina_Modified_Realtime_Voice_Changer_on_Colab.ipynb)
  [Hina Kaggle Mod](https://www.kaggle.com/code/hinabl/public-w-okada-voice-changer)

---
## Virtual Audio Cables (필수: 가상 오디오 케이블)
---

!!! 윈도우용 가상 케이블
  [VAC (Virtual-Audio-Cable by Muzychenko)](https://software.muzychenko.net/freeware/vac470lite.zip) - Lite 버전(무료) 받아서 설치하신 후 재부팅하면 됩니다.
  
!!! Mac 용 가상 케이블
  [블랙홀 가상 오디오 케이블](https://existential.audio/blackhole/) 
  [VB-Audio](https://vb-audio.com/Cable/)

보이스 체인저를 실제 마이크 입력으로 사용하는데 필요한 프로그램들 입니다. 가상 케이블을 사용하지 않으면 보이스체인저에서 나오는 소리(변조된 소리)가 외부로 출력되지 않습니다.

선택한 가상 케이블(VAC Lite)를 설치한 후 WIN+R 열기 'mmsys.cpl' 를 입력하고 기본 오디오 창치를 헤드폰 및 마이크로 다시 변경하고 일반 장치 기본 값과 통신 장치 기본 값을 변경해야 합니다.

---
## 기타 오디오 설정 (마이크 설정)
---
마이크 잡음제거.
[잡음제거 마이크 소리 강화(메이즈)](https://youtu.be/7ciu1M3RMP4?si=3TXrQf9iLSp8lg_F)
해당 영상에서 무료 ai로 잡음제거 해주는 플러그인이 있습니다.([바로보기](https://youtu.be/7ciu1M3RMP4?t=423))  이 영상에서는 무료 버전을 이용하지만 더 좋은 성능을 위해 유료 버전([SuperTone Clear](https://product.supertone.ai/clear))를 이용할 수 도 있습니다. 구매 후 위 부분에 클리어를 추가하시면 됩니다.

---
## Opening on Windows
---

이 가이드 또는 HuggingFace에서 다운로드한 ZIP 파일을 압축 해제합니다. (둘 중 어디서 받아도 동일합니다)

압축을 풀었다면 생성된 폴더 중 MMVCServerSIO 폴더를 바탕화면으로 끌어다 놓습니다.

폴더를 열고 start_http.bat(파일 확장자를 숨긴 경우 start_http)을 실행합니다.

실행하자마자 창이 즉시 닫힌다면, 상단 경로 표시줄을 클릭하고 cmd 를 입력해 CMD 창을 엽니다.

CMD 창의 현재 경로가 Desktop\MMVCServerSIO 같은 실제 폴더 경로가 아니라면
cd Path\to\Desktop\MMVCServerSIO 를 입력해야 합니다.
여기서 Path\to\Desktop 은 실제 바탕화면 경로입니다.
파일 탐색기 상단 경로 표시줄을 클릭 후 ctrl+c 로 복사하고, CMD에서 ctrl+v 로 붙여 넣을 수 있습니다.
마지막으로 CMD 창에 start_http.bat 을 입력하면 음성 변환기가 실행됩니다.
모든 설치가 완료된 후에는 bat 파일 더블 클릭도 정상적으로 동작합니다.

start_http 가 CMD 창에서 실행되면 절대 닫지 마세요.
모든 다운로드가 완료될 때까지 기다리면 자동으로 보이스 체인저가 실행됩니다.

---
## Opening on Mac
---

다운로드한 파일을 압축 해제합니다.

먼저 MMVCServerSIO 를 control 키를 누른 채 클릭(또는 우클릭)하여 실행합니다.
개발자를 확인할 수 없다는 메시지가 뜬다면 동일한 방식으로 한 번 더 실행하면 됩니다.
그러면 터미널이 열리고 몇 초 안에 과정이 완료됩니다.

다음으로 startHTTP.command 를 control 키를 누른 채 클릭(또는 우클릭)하여 실행합니다.
역시 개발자 확인 메시지가 뜨면 동일하게 다시 실행합니다.
터미널이 열리고 실행 과정이 시작됩니다.

즉, 핵심은 MMVCServerSIO 를 먼저 실행한 뒤 startHTTP.command 를 실행하는 것입니다.

---
## Opening On Multi PC setups
---

호스트 머신(= 성능 부담을 지고 다른 PC에 보이스 체인저를 제공하는 PC)에서:

CMD를 열고 ipconfig 를 입력합니다.

여기 표시되는 IPv4 address 가 다른 컴퓨터에서 입력해야 하는 값입니다.
이 IP 뒤에 :18888 을 붙여 접속합니다.

호스트 PC에서 start_https 파일(또는 Mac이라면 starthttps.command)을 실행합니다.
만약 작동하지 않는다면 start_http(Mac은 starthttp.command) 를 대신 사용할 수 있습니다.

다른 컴퓨터에서는 Chrome 기반 브라우저를 사용합니다.
가장 가벼운 브라우저를 원한다면 Ungoogled Chromium을 사용할 수 있습니다.

브라우저 주소창에 ip:18888 형식으로 입력합니다.
여기서 ip 는 CMD에서 확인한 IPv4 주소입니다.
예: 192.168.1.123:18888

---
## Uploading Models NVIDIA MAC & Colab/Kaggle
---

Okada를 열었다면 edit 버튼을 찾아 클릭합니다.

원하는 슬롯을 아무거나 선택합니다. 이미 모델이 있어도 상관없으며, upload 를 눌러 업로드합니다.

모델 타입을 RVC 에서 변경할 필요가 없습니다. RVC는 v1 & v2를 모두 지원하며, AI HUB에서 받는 모든 모델은 기본적으로 RVC입니다. SVC나 BEATRICE 같은 다른 유형의 모델을 사용하는 경우가 아니라면 항상 RVC 로 두면 됩니다.

INDEX 파일은 선택할 필요가 없습니다. 개인적으로는 사용할 가치가 없다고 생각합니다. 그래도 원한다면 함께 업로드할 수도 있습니다.

Colab 사용자는 Web UI 내부에서 모델을 업로드할 때 index 파일을 업로드하지 마세요.
업로드가 멈추고 끝나지 않는 문제가 발생합니다.
Colab은 한 번에 model.pth 파일만 업로드할 수 있습니다.
이 방식이 Colab에서 모델 업로드가 되지 않던 문제를 해결하는 방법입니다.
그 외 과정은 튜토리얼을 그대로 따라 하면 되며, 특히 Hina 버전을 사용하는 것이 가장 잘 작동되는 것으로 보입니다.

Kaggle 사용자라면 두 파일을 모두 정상적으로 업로드할 수 있는 것으로 알고 있습니다.
하지만 만약 멈춘다면 Colab 사용자에게 안내한 방법을 따라주세요.


---
## Uploading Models AMD/INTEL GPUs and fixing it's laggy issue
---

Okada를 열었다면 edit 버튼을 찾아 클릭합니다.

원하는 슬롯을 아무거나 선택합니다. 이미 모델이 있어도 상관없으며 upload 를 누르면 됩니다.

모델 타입을 RVC 에서 변경할 필요가 없습니다. RVC는 v1 & v2를 모두 지원하며, AI HUB에서 받는 모든 모델은 기본적으로 RVC입니다. SVC 또는 BEATRICE 같은 다른 모델 타입이 아니라면 항상 RVC로 두면 됩니다.

INDEX 파일 또한 선택할 필요가 없습니다. 개인적으로는 사용할 가치가 없다고 생각합니다. 물론 원한다면 업로드할 수도 있습니다.

AMD & ARC 사용자라면, 업로드한 모델을 선택하면 UI에 export to onnx라는 새로운 버튼이 나타납니다.

이 버튼을 눌러 ONNX 모델을 생성한 뒤, 다시 edit 메뉴로 돌아가 방금 생성된 onnx 모델로 기존 모델을 덮어써야 합니다.

그 다음, 다른 모델로 한 번 전환한 뒤 다시 방금 업로드한 모델로 돌아가야 모델 타입이 변경된 것을 인식합니다.

AMD & ARC 사용자에게 중요한 점은, 모델이 ONNX 형식으로 변환된 후 GPU Selector 옵션을 하나씩 모두 테스트해야 한다는 것입니다.
다른 옵션과 비교해 유독 렉이 없는 옵션이 실제 자신의 GPU이며, 그 옵션을 선택해 사용하면 됩니다.
또는 작업 관리자(Task Manager) 의 성능 탭에서 자신의 GPU 번호를 직접 확인할 수도 있습니다.

테스트 시에는 반드시 권장 설정을 사용하는 상태여야 하며, 작업 관리자에서 성능 탭을 열어 GPU 정보를 확인해야 합니다.

TLDR 해결법:
ONNX로 변환(Export to ONNX) → 변환된 ONNX 모델을 다시 업로드 → 다른 목소리로 전환 후 다시 돌아와 변경 사항 인식시키기.


---
## 오디오 설정
---

S. Threshold:
오디오 변환이 시작되기 위해 필요한 최소 소리 크기입니다.
상단의 IN Gain 값을 올리면, 여기서 무엇을 설정하든 적용되지 않습니다.
이 수치보다 낮으면 무음으로 간주되므로 Silence Threshold 라는 이름이 붙은 것입니다.

INPUT – 당신의 마이크
OUTPUT – [Virtual Audio Cable](https://rentry.co/VoiceChangerGuide#virtual-audio-cables-mandatory)

→ 다른 앱에서 보이스 체인저를 사용하려면 반드시 필요합니다.

MONITOR – 헤드폰
→ 실시간 모니터링을 원한다면 사용할 수 있지만, 딜레이가 있어 대부분 사람들에게 혼란을 줄 수 있습니다.
그래도 초기 테스트에는 유용합니다.

Client Mode 가 더 간단하며, 즉시 작동해야 합니다.

Server Mode 사용 시에는 선택하는 모든 드라이버(ASIO > WASAPI > MME)가 서로 일치해야 합니다.
또한 MMSYS.CPL(윈도우 사운드 설정)에서 모든 샘플 레이트(Sample Rate) 가 동일해야 합니다.

IN Gain을 올리면 마이크의 배경 소음도 함께 증가합니다.
SteelSeries Sonar 같은 프로그램을 사용하면 소리가 Okada에 전달되기 전에 불필요한 잡음을 제거할 수 있습니다.

---
## How to Find Settings for Gaming
---

-게임용 기본 설정인 192 Chunk 와 8192 Extra 로 시작하세요.

플레이하려는 게임을 실행한 뒤 반드시 FPS 제한(CAP YOUR FPS) 을 걸어야 합니다. 이를 위해 RTSS 사용을 권장합니다.

FPS가 제한된 상태에서 Okada의 출력(Output)을 헤드폰으로 변경합니다.
이렇게 하면 Chunk 값을 조절할 때 생기는 오디오 글리치(끊김, 딜레이 등)를 직접 들을 수 있습니다.
목표는 아래 문제가 발생하지 않는 선에서 Chunk 값을 가능한 한 낮추는 것입니다:

FPS 감소

음성이 버벅거리거나 반복되는 현상

이렇게 테스트하여 찾은 값이 앞으로 항상 사용할 최적 Chunk 값입니다.
그 값에 따른 딜레이는 곧 익숙해지니 신경 쓰지 않아도 됩니다.

마지막으로 Extra 값을 조절할 수 있습니다.
이 값은 음성의 선명도를 조금 향상시키지만, 수치가 높아질수록 CPU 사용량도 증가한다는 점을 기억하세요.

---
# Settings (Baseline)
---

<html>
<body>
<!--StartFragment--><p data-start="117" data-end="207">!!! Note<br data-start="125" data-end="128">
현재 표시된 출력 설정이 명확하지 않다면, <strong data-start="152" data-end="179">Chunk 값을 한 단계씩 크게 올리세요.</strong><br data-start="179" data-end="182">
예: <code data-start="185" data-end="207">96 ➡️ 112 ➡️ 128 ...</code></p>
<p data-start="209" data-end="273">AMD 또는 INTEL ARC 사용자라면 <strong data-start="232" data-end="273">반드시 모델을 ONNX로 EXPORT한 후 다시 업로드해야 합니다.</strong></p>
<p data-start="275" data-end="357">FCPE가 출시되었습니다.<br data-start="289" data-end="292">
→ 더 적은 자원 사용, 더 낮은 Chunk에서도 동작 가능<br data-start="325" data-end="328">
→ 음질은 약간 떨어지지만 <strong data-start="343" data-end="357">사용할 가치 충분함</strong></p>
<hr data-start="359" data-end="362">
<h3 data-start="364" data-end="407">GPU Chart for Known Working Chunk&amp;Extra</h3>
<hr data-start="408" data-end="411">
<h4 data-start="413" data-end="430">Nvidia GPU's</h4>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Nvidia GPU’s | Chunk+Extra | 랙 있음? Chunk를 올리세요
-- | -- | --
RTX 40-series | 80 chunk + 16384 extra | 96 chunk + 16384 extra
RTX 30-series | 96 chunk + 16384 extra | 112 chunk + 16384 extra
RTX 20-series | 112 chunk + 16384 extra | 128 chunk + 16384 extra
GTX 16-series | 128 chunk + 8192 extra | 192 chunk + 8192 extra
GTX 10-series | 128 chunk + 8192 extra | 192 chunk + 8192 extra

</div></div>
<hr data-start="1289" data-end="1294">
<p data-start="1296" data-end="1384">!!! Note<br data-start="1304" data-end="1307">
<strong data-start="1307" data-end="1339">Mac RMVPE_ONNX ➡️ CREPE_TINY</strong><br data-start="1339" data-end="1342">
credit to @elektroeblan for the settings</p>
<ul data-start="1385" data-end="1472">
<li data-start="1385" data-end="1428">
<p data-start="1387" data-end="1428">Macbook Pro M1 — 192 chunk, 8–16k extra</p>
</li>
<li data-start="1429" data-end="1472">
<p data-start="1431" data-end="1472">Macbook Pro M2 — 192 chunk, 8–16k extra</p>
</li>
</ul>
<hr data-start="1474" data-end="1477">
<p data-start="1479" data-end="1535">!!! Note<br data-start="1487" data-end="1490">
<strong data-start="1490" data-end="1535">Colab &amp; Kaggle은 항상 RMVPE 또는 RMVPE_ONNX 사용</strong></p>
<p data-start="1537" data-end="1711">Colab NO INDEX : <code data-start="1554" data-end="1569">f0-RMVPE_ONNX</code>, Chunk 96, Extra 8192<br data-start="1591" data-end="1594">
Colab WITH INDEX : <code data-start="1613" data-end="1628">f0-RMVPE_ONNX</code>, Chunk 112, Extra 4096<br data-start="1651" data-end="1654">
Kaggle P100 GPU : <code data-start="1672" data-end="1687">f0-RMVPE_ONNX</code>, Chunk 64, Extra 8192</p>
<blockquote data-start="1713" data-end="1793">
<p data-start="1715" data-end="1793">이는 <strong data-start="1718" data-end="1738">최적 상황(좋은 인터넷 속도)</strong> 기준입니다.<br data-start="1745" data-end="1748">
인터넷이 느릴수록 온라인 인스턴스 사용 시 Chunk 값을 더 높여야 합니다.</p>
</blockquote>
<ul data-start="1795" data-end="1869">
<li data-start="1795" data-end="1869">
<p data-start="1797" data-end="1869">일반적인 인터넷(100Mbps 미만) 사용자라면 <strong data-start="1824" data-end="1837">192 chunk</strong> 로 시작하고, Extra 값은 위와 동일하게 사용하세요.</p>
</li>
</ul>
<hr data-start="1871" data-end="1874">
<p data-start="1876" data-end="1904">!!! Note Advanced Settings</p>
<pre class="overflow-visible!" data-start="1905" data-end="2115"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">Protocol :</span></span><span> </span><span><span class="hljs-string">Sio</span></span><span> </span><span><span class="hljs-string">또는</span></span><span> </span><span><span class="hljs-string">Rest</span></span><span> </span><span><span class="hljs-string">(둘</span></span><span> </span><span><span class="hljs-string">다</span></span><span> </span><span><span class="hljs-string">시험해보고</span></span><span> </span><span><span class="hljs-string">더</span></span><span> </span><span><span class="hljs-string">나은</span></span><span> </span><span><span class="hljs-string">쪽</span></span><span> </span><span><span class="hljs-string">선택)</span></span><span>  
</span><span><span class="hljs-string">Crossfade</span></span><span> </span><span><span class="hljs-number">4096   </span></span><span><span class="hljs-string">start</span></span><span> </span><span><span class="hljs-number">0.2</span></span><span>   </span><span><span class="hljs-string">end</span></span><span> </span><span><span class="hljs-number">0.8</span></span><span>  
</span><span><span class="hljs-string">Trancate</span></span><span> </span><span><span class="hljs-number">300</span></span><span>  
</span><span><span class="hljs-string">Silencefront</span></span><span> </span><span><span class="hljs-string">Off</span></span><span>  
</span><span><span class="hljs-string">Protect</span></span><span> </span><span><span class="hljs-number">0.5</span></span><span>  
</span><span><span class="hljs-attr">RVC Quality :</span></span><span> </span><span><span class="hljs-string">Low</span></span><span>  
  </span><span><span class="hljs-string">→</span></span><span> </span><span><span class="hljs-string">High로</span></span><span> </span><span><span class="hljs-string">올리면</span></span><span> </span><span><span class="hljs-string">GPU/CPU</span></span><span> </span><span><span class="hljs-string">사용량이</span></span><span> </span><span><span class="hljs-string">크게</span></span><span> </span><span><span class="hljs-string">증가하지만</span></span><span> </span><span><span class="hljs-string">체감</span></span><span> </span><span><span class="hljs-string">차이는</span></span><span> </span><span><span class="hljs-string">거의</span></span><span> </span><span><span class="hljs-string">없음</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2117" data-end="2120">
<p data-start="2122" data-end="2296">!!! DO NOT<br data-start="2132" data-end="2135">
<strong data-start="2135" data-end="2163">PASSTHRU 버튼을 절대 누르지 마세요.</strong><br data-start="2163" data-end="2166">
이 버튼을 누르면 <strong data-start="2176" data-end="2206">변환된 목소리가 아닌 실제 목소리가 그대로 송출</strong>됩니다.<br data-start="2210" data-end="2213">
대부분의 사용자에게 Passthru는 완전히 불필요한 기능입니다.<br data-start="2249" data-end="2252">
이 아이콘은 <strong data-start="2259" data-end="2286">항상 밝은 녹색(GLOWING GREEN)</strong> 상태여야 합니다.</p><!--EndFragment-->
</body>
</html>
---
# Useful
---
## Enabling max performance on Nvidia
---

The most important thing of the W-Okada Voice Changer is your GPU clock speeds, in NV Control Panel, enabling "Prefer Maximum Performance" on your card already makes the performance infinitely better. The next thing you can do is undervolting.

Manage 3D settings > Global Settings > Power Management Mode > Prefer Maximum Performance

---
## Explanations
---

!!! Note Chunk & Extra
	Chunk, the lower this is the less latency you have for the voice to come out, but the lower the quality becomes each time, you find the one where it doesn't have any audio glitches, i.e. stuttering, repeating words, cutting in and out, or laggy
	Extra start with 4096 while testing your chunk values, The larger this value is the more CPU resources it uses, I would say there is zero point in going higher than the 32768 value. It can however make your voice clearer.

!!! Note Tune & index
	Tune is voice dependent so female to male you want a NEGATIVE tune usually -12, female to female you ideally don't have to change anything but you might have to depending on how soft your voice is in comparison, Male to female you want a POSITIVE tune usually +12,
	Index is only really beneficial if your Accent is HEAVY, or DOESN'T MATCH the person's accent you want. But the cost is CPU usage, 300% more usage to be exact. I recommend not using this, and just speaking naturally.

---
## Noise Suppression not working
---
If the inbuilt noise suppression isn't enough just grab yourself Steelseries Sonar, it is the safest method for noise suppression, and it works on every windows setup, with little resource usage.

Mac users the only thing i know of is Krisp, but im pretty sure its a paid thing, if you find a free alternative go to the top, and DM me. 

Linux users you have audio effects you can just integrate into your mic using easyeffects or pulseeffects

---
## Crackle Fixes (Windows)
---

open task manager hit details

right click audiodg.exe and set Priority to HIGH

right click it again and press set affinity and only have an EVEN number CPU core set, 2 is what I use. AKA everything unchecked except CPU 2

This gets rid of any potential static or crackles from happening.

[ProcessLasso](https://bitsum.com) can make the audiodg.exe setting continuously reapply every boot


---
## Discord Crackle Fixes
---

Input : Virtual Cable (you can rename your virtual cable in the classic windows sound control panel like I did below)

Output : Headphones (or steelseries sonar chat)

Echo Cancellation : Turn this off, when testing in voice & video it causes your voice to cut in and out

Audio Subsystem : Legacy if you are still experiencing crackles, if not Standard.

![DiscordSettings1](https://i.postimg.cc/8Pbps9q9/Discord-Settings-1.png)
![DiscordSettings2](https://i.postimg.cc/Z5KTNjmR/Discord-Settings-2.png)
![DiscordSettings3](https://i.postimg.cc/TY9KBCJj/Discord-Settings-3.png)

---
## QOL Only for Advanced Users who have ZERO ISSUES.
---

!!! Note VBS Script, removes the CMD window (only use if you have no issues)
	Set WshShell = CreateObject("WScript.Shell") 
	WshShell.Run chr(34) & "C:\PATH\TO\MMVCServerSIO\start_http.bat" & Chr(34), 0
	Set WshShell = Nothing
> ignore the blue text, just copy all three lines, paste & save as file ending with .vbs

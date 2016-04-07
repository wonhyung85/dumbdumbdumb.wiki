<h1>Visual Studio Code 다운로드</h1>
<p>아래 링크에서 다운로드 후 설치<br/>
<a href="https://code.visualstudio.com/download">Visual Studio Code 다운로드</a></p>

<h1>Unity Asset 설정</h1>
<ol start="1">
<li>Unity 메인 메뉴의 Windows -> Asset Store 에서 VSCode 검색 후 설치<br/>(이후 프로젝트 생성시 마다 설치된 VSCode Asset 을 포함해서 생성할 수 있음</li>
<li>Unity -> Preferences -> External Tools의  External Script Editor 에서 Visual Studio Code 응용프로그램 선택</li>
<li>메인 메뉴에서 Assets -> Open C# Project In Code 로 해당 프로젝트를 VSCode에서 열수 있음.</li>
<li>처음 VSCode로 C# Project를 열었을 경우 상단에 C# Plugins을 설치 하라고 나옴. 설치하삼</li>
</ol>

<h1>Package 설치</h1>
<p>IntelliSence 사용시 아래 하단에 OmniSharp(VSCode에서 C# Plugins설치시 자동설치됨) 실행이 실패했다고 나올 수 있음.<br/>그럴 경우 추가 Package를 설치해 줘야함.<br/>HomeBrew 설치해 놓은 경우는 터미널에서 <code>brew install mono</code><br/>직접 설치 해야 할 경우  <a href="http://www.mono-project.com/download/#download-mac">Mono Package 다운로드</a>에서 알맞게 다운로드 후 설치</p>
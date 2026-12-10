<body>
<header>
<div class="wrap">
<p class="eyebrow">시멘틱웹시스템구축론연구 · 기말 프로젝트</p>
<h1>판소리·국악 전승 계보와 유파 온톨로지</h1>
<p>판소리 명창의 유파, 보유 바탕, 전승의 계보를 추적하여 OWL 온톨로지로 정리했습니다. 팀 박동(박사동기) · 박우정 · 문성하</p>
<div class="stats">
<div class="stat"><b>6</b><span>사람</span></div>
<div class="stat"><b>2</b><span>유파</span></div>
<div class="stat"><b>5</b><span>판소리 바탕</span></div>
<div class="stat"><b>4</b><span>전승(사사)</span></div>
<div class="stat"><b>2</b><span>보유자 인정</span></div>
</div>
<div class="btns">
<a class="btn" href="%EB%B0%95%EB%8F%99_ext.ttl" download>온톨로지 내려받기 (.ttl)</a>
<a class="btn alt" href="https://github.com/wjungp/sementicpakdong.github.io">GitHub 저장소</a>
</div>
</div>
</header>
<main>
<div class="wrap">

<section>
<h2>전승 계보</h2>
<ul class="tl">
<li><span class="yr">1871</span><span class="who">송우룡 → 송만갑</span><span class="sch">동편제</span></li>
<li><span class="yr">1874</span><span class="who">박만순 → 송만갑</span><span class="sch">동편제</span></li>
<li><span class="yr">1961</span><span class="who">김소희 → 성창순</span><span class="sch">서편제</span></li>
<li><span class="yr">1964</span><span class="who">정응민 → 성창순</span><span class="sch">서편제</span></li>
</ul>
<p>보유자 인정: 김소희 춘향가(1964), 성창순 심청가(1991). 제자로 참여한 전승과 그 전승의 스승을 잇는 속성 체인(<code>studiedUnder = discipleIn ∘ hasMaster</code>)으로 사승 관계가 추론됩니다.</p>
</section>

<section>
<h2>모델링</h2>
<div class="card"><h3>사람과 사건을 분리</h3><p>사람·판소리 바탕·유파는 개체, 전승(사사)·보유자 인정은 이벤트 클래스로 두고 서로소로 선언했습니다. 전승 한 건이 스승·제자·바탕·유파·시작 연도를 묶습니다.</p></div>
<div class="card"><h3>유파는 클래스가 아닌 인스턴스</h3><p>동편제·서편제는 학설에 따라 개편되므로 하위 클래스가 아니라 School의 인스턴스로 두었습니다.</p></div>
<div class="card teal"><h3>클래스</h3><p>Person(사람) · PansoriWork(판소리 바탕) · School(유파) · Transmission(전승) · HolderRecognition(보유자 인정)</p></div>
</section>

<section>
<h2>명창과 소속 유파·보유 바탕</h2>
<div class="scroll">
<table>
<tr><th>명창</th><th>유파</th><th>보유 바탕</th><th>위키데이터</th></tr>
<tr><td>박만순</td><td>동편제</td><td>춘향가, 적벽가</td><td><a href="https://www.wikidata.org/entity/Q12596623">Q12596623</a></td></tr>
<tr><td>송우룡</td><td>동편제</td><td>춘향가, 흥보가, 적벽가, 심청가, 수궁가</td><td><a href="https://www.wikidata.org/entity/Q16178798">Q16178798</a></td></tr>
<tr><td>송만갑</td><td>동편제</td><td>춘향가, 흥보가, 적벽가, 심청가, 수궁가</td><td><a href="https://www.wikidata.org/entity/Q12602876">Q12602876</a></td></tr>
<tr><td>정응민</td><td>서편제</td><td>춘향가, 심청가, 수궁가</td><td><a href="https://www.wikidata.org/entity/Q12615916">Q12615916</a></td></tr>
<tr><td>김소희</td><td>서편제</td><td>춘향가</td><td><a href="https://www.wikidata.org/entity/Q6409431">Q6409431</a></td></tr>
<tr><td>성창순</td><td>서편제</td><td>춘향가, 흥보가, 심청가, 수궁가</td><td><a href="https://www.wikidata.org/entity/Q12602139">Q12602139</a></td></tr>
</table>
</div>
</section>

<section>
<h2>품질 검증</h2>
<div class="card teal"><h3>OntoClean</h3><p>5개 클래스의 경직성·동일성·단일성·의존성을 점검하여 모두 유지했습니다.</p></div>
<div class="card teal"><h3>일관성 검사</h3><p>사람에게 사건용 속성을 쓰면서 생긴 Person·Transmission 동시 소속 모순을, 사람용 속성 hasRepertoire·affiliatedWithSchool을 신설해 해결했습니다. 재검사 결과 비일관 개체는 없었습니다.</p></div>
<div class="card teal"><h3>SHACL</h3><p>역량 질문 CQ1~CQ5(스승·제자·바탕·유파·시작 연도)를 셰이프로 검증했습니다. 정상 데이터는 위반이 없었고, 일부러 만든 시험 데이터의 위반 4건이 모두 검출되었습니다.</p></div>
<div class="card teal"><h3>위키데이터 연결</h3><p>사람 6·유파 2·바탕 5, 모두 13개 개체에 <code>skos:closeMatch</code>를 연결했고 한국어 라벨 13개가 모두 일치했습니다. 소속 유파·사사 관계·보유 바탕은 위키데이터에 없어 이 온톨로지가 보강합니다.</p></div>
</section>

</div>
</main>
<footer>
<div class="wrap">시멘틱웹시스템구축론연구 기말 프로젝트 · 팀 박동(박사동기) · 라이선스 <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></div>
</footer>
</body>
</html>

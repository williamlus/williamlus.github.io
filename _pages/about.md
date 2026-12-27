---
permalink: /
title: "Weiqi Lu (卢伟奇)"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am Weiqi (William) Lu, a fourth-year Ph.D. candidate in [CASTLE (Code AnalysiS, Testing and LEarning) Lab](https://castlelab.github.io/) at [The Hong Kong University of Science and Technology](https://hkust.edu.hk/) (HKUST), supervised by [Prof. S. C. Cheung](https://www.cse.ust.hk/~scc/) (IEEE Fellow, Chair Professor) and [Prof. Yongqiang Tian](https://yqtian.com/) (Monash University), and supported by the [Hong Kong PhD Fellowship Scheme (HKPFS)](https://cerg1.ugc.edu.hk/hkpfs/index.html). Prior to this, I earned my B.Sc. in Computer Science and Mathematics at HKUST.

My research focuses on **software engineering**, aiming to improve the **correctness and reliability of complex modern software systems**. My Ph.D. work centers on **automated testing of data visualization libraries** at the intersection of **SE/PL, VIS/HCI, and AI/CV**, combining semantic modeling, metamorphic transformations, and visual oracles. More broadly, I am interested in **LLM-based testing, code generation, and maintaining AI-generated codebases**, as well as applying **constraint solving and formal reasoning** to compilers, scientific computing, and machine learning systems.

## Publications

{% include base_path %}
{% assign all_pubs = site.publications | sort: "date" | reverse %}
{% assign peer_reviewed = all_pubs | where: "category", "conferences" %}
{% assign preprints = all_pubs | where: "category", "manuscripts" %}
{% if peer_reviewed.size > 0 %}
<div class="pub-group-title">Peer-Reviewed</div>
<ul class="pub-list">
{%- for post in peer_reviewed %}
{% include archive-single-cv.html %}
{%- endfor %}
</ul>
{% endif %}
{% if preprints.size > 0 %}
<div class="pub-group-title">Preprints</div>
<ul class="pub-list">
{%- for post in preprints %}
{% include archive-single-cv.html %}
{%- endfor %}
</ul>
{% endif %}

## Honors and Awards

- **2026:** #10 at HKUST, Hong Kong Joint Collegiate Programming Contest (HKJCPC 2026).
- **2025:** ACM SIGSOFT CAPS Award.
- **2023 - 2027:** Hong Kong PhD Fellowship Award (Hong Kong's top PhD scholarship).
- **2023:** HKUST RedBird PhD Award.
- **2023:** HKUST Academic Achievement Medal (highest academic honor at graduation).
- **2022:** The 17th Epsilon Fund Honorable Mention (outstanding mathematical scholarship).
- **2022:** Tin Ka Ping Scholarship (Exchange).
- **2022:** HKUST Alumni Endowment Fund High Flyers Program Scholarship.
- **2020 - 2023:** Chiaphua Industries Limited Scholarship for Chinese Undergraduate Students.
- **2020 - 2023:** University's Scholarship Scheme for Continuing Undergraduate Students.
- **2019 - 2023:** Dean's List for the School of Engineering.

## Teaching and Service

- **2025 Spring, 2026 Spring:** COMP5111 Fundamentals of Software Testing and Analysis.
- **2024 Spring:** COMP2211 Exploring Artificial Intelligence.
- **2025 - 2026:** Reviewer for top-tier (CCF-A / CORE A*) software engineering venues, including ICSE 2026, FSE 2026, ASE 2025-2026, and ISSTA 2025-2026.

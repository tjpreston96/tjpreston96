<div align="center">
  <!--  About Me  -->
  <div>
    <a href="https://www.linkedin.com/in/tjpatt/"><img src="https://img.shields.io/badge/-LinkedIn-0077B5?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPkxpbmtlZEluPC90aXRsZT48cGF0aCBkPSJNMjAuNDQ3IDIwLjQ1MmgtMy41NTR2LTUuNTY5YzAtMS4zMjgtLjAyNy0zLjAzNy0xLjg1Mi0zLjAzNy0xLjg1MyAwLTIuMTM2IDEuNDQ1LTIuMTM2IDIuOTM5djUuNjY3SDkuMzUxVjloMy40MTR2MS41NjFoLjA0NmMuNDc3LS45IDEuNjM3LTEuODUgMy4zNy0xLjg1IDMuNjAxIDAgNC4yNjcgMi4zNyA0LjI2NyA1LjQ1NXY2LjI4NnpNNS4zMzcgNy40MzNjLTEuMTQ0IDAtMi4wNjMtLjkyNi0yLjA2My0yLjA2NSAwLTEuMTM4LjkyLTIuMDYzIDIuMDYzLTIuMDYzIDEuMTQgMCAyLjA2NC45MjUgMi4wNjQgMi4wNjMgMCAxLjEzOS0uOTI1IDIuMDY1LTIuMDY0IDIuMDY1em0xLjc4MiAxMy4wMTlIMy41NTVWOWgzLjU2NHYxMS40NTJ6TTIyLjIyNSAwSDEuNzcxQy43OTIgMCAwIC43NzQgMCAxLjcyOXYyMC41NDJDMCAyMy4yMjcuNzkyIDI0IDEuNzcxIDI0aDIwLjQ1MUMyMy4yIDI0IDI0IDIzLjIyNyAyNCAyMi4yNzFWMS43MjlDMjQgLjc3NCAyMy4yIDAgMjIuMjIyIDBoLjAwM3oiLz48L3N2Zz4%3D" /></a>
    <a href="https://github.com/tjpreston96"><img src="https://img.shields.io/github/followers/tjpreston96?color=black&label=GitHub&logo=GitHub&logoColor=white&style=flat-square" /></a>
    <a href="mailto:tpatterson.dev@gmail.com"><img src="https://img.shields.io/badge/-Gmail-D14836?style=flat-square&logo=Gmail&logoColor=white" /></a>
  </div>
  
  <h1> Tyler Patterson (He/Him) </h1>
  <p>
    I am a full-stack software engineer with the big picture in mind. I pride myself as a pragmatic problem solver with a passion for personal growth. My educational background in healthcare administration, drive to find divergent solutions, and willingness to help facilitate growth in colleagues, makes me a strong foundational element of any company. I foster organization, functionality, and efficiency in people, groups, and code.
  </p>
  
  
  <!--  Current Projects (homelab; added as they ship)  -->
  <h2>Current Projects 🖥️</h2>
  <p><i>Homelab projects self-hosted on my home server, added here as they ship.</i></p>

  <h3>Home Control 🏠</h3>
  <p>A self-hosted smart-home dashboard for a counter-mounted iPad and a foldable phone, built on Home Assistant in a VM on my home server.</p>
  <p>
    <b>Dashboard:</b> rooms, lighting, climate, a fireplace, pet devices, cameras, weather and energy at a glance, plus a Household page with the vacuum map, the car and package deliveries<br/>
    <b>Fitness:</b> weight, body measurements, activity, heart, sleep, workouts and nutrition from Apple Health, sent by Health Auto Export to a small receiver service I wrote<br/>
    <b>Automations:</b> sunset and wind-down lighting, power-cut recovery, a daily utility-bill catch-up and a phone alert when an integration needs to sign in again<br/>
    <b>Design:</b> "Silver &amp; Ink", a dark, serif, frosted-glass theme with its own written design spec and WCAG 2.2 AA checks; one-screen iPad layout and a scrolling phone layout<br/>
    <b>Principles:</b> real data only (missing data shows as unavailable), local-first, home-network only with HTTPS<br/>
    <b>Stack:</b> Home Assistant OS, Unraid, a custom Lovelace card built from modular JavaScript by a Node build script, headless-browser screenshot checks at every device size, YAML template sensors, Docker
  </p>

  <h3>Smart Mirror 🪞</h3>
  <p>A retired fitness mirror, reflashed to run <a href="https://github.com/git-nimrod/glass-panes">Glass Panes</a> and driven by Home Assistant.</p>
  <p>
    <b>Layouts:</b> Home, Travel (drive times and hourly weather), News (a newspaper-style front page), Training, Moonlight and a Seasonal countdown, picked from Apple Home by color<br/>
    <b>Game Day:</b> follows whatever game is on the Apple TV, delayed to match the stream, with a team-color scoreboard, scorers, last play, standings and a confetti win screen<br/>
    <b>Presence:</b> the screen turns fully off when nobody is in the room
  </p>

  <h3>Home Server 🗄️</h3>
  <p>The Unraid box everything above runs on.</p>
  <p>
    <b>Storage:</b> ZFS mirror on two NVMe drives for apps and VMs; a parity array for media and backups<br/>
    <b>Services:</b> photos, recipes, media streaming, uptime and speed monitoring, and a self-hosted secrets manager, all in Docker with pinned versions and health checks<br/>
    <b>Network:</b> network-wide ad blocking, a reverse proxy with automatic certificates and VPN-only remote access
  </p>

  <h3>Open Source Contributions 🤝</h3>
  <p>
    Bug reports and feature requests from running these projects day to day:<br/>
    <b><a href="https://github.com/git-nimrod/glass-panes/issues?q=is%3Aissue+author%3Atjpreston96">Glass Panes</a>:</b> 11 bug reports and feature requests, all closed as completed<br/>
    <b><a href="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/issues?q=is%3Aissue+author%3Atjpreston96">Mail and Packages</a>:</b> Amazon Locker deliveries (<a href="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/issues/1600">#1600</a>, <a href="https://github.com/moralmunky/Home-Assistant-Mail-And-Packages/issues/1602">#1602</a>)<br/>
    <b><a href="https://github.com/Mosher23/Halthy/issues?q=is%3Aissue+author%3Atjpreston96">Halthy</a>:</b> three bugs and a feature request (<a href="https://github.com/Mosher23/Halthy/issues/8">#8</a>, <a href="https://github.com/Mosher23/Halthy/issues/9">#9</a>, <a href="https://github.com/Mosher23/Halthy/issues/10">#10</a>, <a href="https://github.com/Mosher23/Halthy/issues/11">#11</a>)
  </p>


  <!--  Past Projects  -->
  <h2>Past Projects 💻</h2>

  <p>
    <a href="https://github.com/tjpreston96/AniApp-Frontend"><img width="400" alt="AniApp-Frontend" src="https://github-readme-stats.vercel.app/api/pin/?username=tjpreston96&repo=AniApp-Frontend&theme=dark&hide_border=true&cache_seconds=14400" /></a>
    <a href="https://github.com/tjpreston96/AniApp-Backend"><img width="400" alt="AniApp-Backend" src="https://github-readme-stats.vercel.app/api/pin/?username=tjpreston96&repo=AniApp-Backend&theme=dark&hide_border=true&cache_seconds=14400" /></a>
  </p>
  <p>
    <a href="https://github.com/tjpreston96/home_manager"><img width="400" alt="home_manager" src="https://github-readme-stats.vercel.app/api/pin/?username=tjpreston96&repo=home_manager&theme=dark&hide_border=true&cache_seconds=14400" /></a>
    <a href="https://github.com/tjpreston96/HackerRank_Solutions"><img width="400" alt="HackerRank_Solutions" src="https://github-readme-stats.vercel.app/api/pin/?username=tjpreston96&repo=HackerRank_Solutions&theme=dark&hide_border=true&cache_seconds=14400" /></a>
  </p>
  <p>
    <a href="https://github.com/tjpreston96/Django_React_Notes"><img width="400" alt="Django_React_Notes" src="https://github-readme-stats.vercel.app/api/pin/?username=tjpreston96&repo=Django_React_Notes&theme=dark&hide_border=true&cache_seconds=14400" /></a>
    <a href="https://github.com/tjpreston96/group-video-chat"><img width="400" alt="group-video-chat" src="https://github-readme-stats.vercel.app/api/pin/?username=tjpreston96&repo=group-video-chat&theme=dark&hide_border=true&cache_seconds=14400" /></a>
  </p>


  <!--  Certifications  -->
  <h2>Certifications 🎓</h2>
  
  <p>
    <img width="140" alt="AWS Certified Solutions Architect, Associate (SAA-C02)" src="https://images.credly.com/size/150x150/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" />
    <img width="140" alt="IBM Garage Method for Cloud Advocate" src="https://images.credly.com/size/150x150/images/59b78dac-c708-46c6-986b-a918efeb1606/IBM_Garage_Method_for_Cloud_-_Advocate.png" />
  </p>


  <!--  Languages and Tools  -->
  <h2>Languages and Tools 🧰</h2>

  <p>
    <b>Languages</b><br/>
    <a href="#"><img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Python3-3776AB?style=flat-square&logo=Python&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Elixir-4B275F?style=flat-square&logo=elixir&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-CSS3-1572B6?style=flat-square&logo=css&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-YAML-CB171E?style=flat-square&logo=yaml&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Markdown-000000?style=flat-square&logo=Markdown&logoColor=white" /></a>
  </p>
  <p>
    <b>Frameworks and Runtimes</b><br/>
    <a href="#"><img src="https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=React&logoColor=black" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-NodeJS-339933?style=flat-square&logo=Node.js&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Django-092E20?style=flat-square&logo=django" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Phoenix-FD4F00?style=flat-square&logo=phoenixframework&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-LiveView-FD4F00?style=flat-square&logo=phoenixframework&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Bootstrap-563D7C?style=flat-square&logo=bootstrap&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Material_UI-0081CB?style=flat-square&logo=mui&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Semantic_UI-16aea4?style=flat-square&logo=semantic-ui&logoColor=white" /></a>
  </p>
  <p>
    <b>Cloud, DevOps and Security</b><br/>
    <a href="#"><img src="assets/badges/aws.svg" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Azure-0078D4?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPk1pY3Jvc29mdCBBenVyZTwvdGl0bGU%2BPHBhdGggZD0iTTIyLjM3OSAyMy4zNDNhMS42MiAxLjYyIDAgMCAwIDEuNTM2LTIuMTR2LjAwMkwxNy4zNSAxLjc2QTEuNjIgMS42MiAwIDAgMCAxNS44MTYuNjU3SDguMTg0QTEuNjIgMS42MiAwIDAgMCA2LjY1IDEuNzZMLjA4NiAyMS4yMDRhMS42MiAxLjYyIDAgMCAwIDEuNTM2IDIuMTM5aDQuNzQxYTEuNjIgMS42MiAwIDAgMCAxLjUzNS0xLjEwM2wuOTc3LTIuODkyIDQuOTQ3IDMuNjc1Yy4yOC4yMDguNjE4LjMyLjk2Ni4zMm0tMy4wODQtMTIuNTMxIDMuNjI0IDEwLjczOWEuNTQuNTQgMCAwIDEtLjUxLjcxM3YtLjAwMWgtLjAzYS41NC41NCAwIDAgMS0uMzIyLS4xMDZsLTkuMjg3LTYuOWg0Ljg1M202LjMxMyA3LjAwNmMuMTE2LS4zMjYuMTMtLjY5NC4wMDctMS4wNThMOS43OSAxLjc2YTEuNzIyIDEuNzIyIDAgMCAwLS4wMDctLjAyaDYuMDM0YS41NC41NCAwIDAgMSAuNTEyLjM2Nmw2LjU2MiAxOS40NDVhLjU0LjU0IDAgMCAxLS4zMzguNjg0Ii8%2BPC9zdmc%2B" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Kubernetes-326ce5?style=flat-square&logo=kubernetes&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Docker-008ee6?style=flat-square&logo=docker&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Heroku-430098?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPkhlcm9rdTwvdGl0bGU%2BPHBhdGggZD0iTTIwLjYxIDBIMy4zOUMyLjE4OSAwIDEuMjMuOTYgMS4yMyAyLjE2djE5LjY4MWMwIDEuMTk4Ljk1OSAyLjE1OSAyLjE2IDIuMTU5aDE3LjIyYzEuMiAwIDIuMTU5LS45NjEgMi4xNTktMi4xNTlWMi4xNkMyMi43Ny45NiAyMS44MTEgMCAyMC42MSAwem0uOTYgMjEuODQxYzAgLjUzOS0uNDIxLjk2LS45Ni45NkgzLjM5Yy0uNTQgMC0uOTYtLjQyMS0uOTYtLjk2VjIuMTZjMC0uNTQuNDItLjk2MS45Ni0uOTYxaDE3LjIyYy41MzkgMCAuOTYuNDIxLjk2Ljk2MXYxOS42ODF6TTYuNjMgMjAuMzk5TDkuMzMgMThsLTIuNy0yLjR2NC43OTl6bTkuNzItOS43MTljLS40NzktLjQ4LTEuMzc5LTEuMDgtMi44NzktMS4wOC0xLjYyMSAwLTMuMzAxLjQyMS00LjUuODRWMy42aC0yLjR2MTAuMzhsMS42OC0uNzhzMi43Ni0xLjI2IDUuMTYtMS4yNmMxLjIgMCAxLjUuNjYgMS41IDEuMjZ2Ny4yaDIuNHYtNy4yYy4wNTktLjE3OS4wNTktMS41MDEtLjk2MS0yLjUyek0xMy4xNyA3LjVoMi40YzEuMDgtMS4yNiAxLjYyLTIuNTIxIDEuOC0zLjloLTIuMzk5Yy0uMjQxIDEuMzc5LS44NDEgMi42NC0xLjgwMSAzLjl6Ii8%2BPC9zdmc%2B" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Travis_CI-white?style=flat-square&logo=travis" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Wiz-0254EC?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjM2NCAtMSA3MiA2MiI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik00MzQuMiwyOS42NmMuMTguMDQuMzMuMTQuNDUuMjhzLjE3LjMyLjE3LjVoMGMwLC4xOC0uMDYuMzYtLjE3LjVzLS4yNy4yNC0uNDUuMjhjLTYuNTYsMS41MS0xNi41LDQuNDUtMjAuNTYsOC41cy02Ljk4LDEzLjk5LTguNDksMjAuNTZjLS4wNC4xOC0uMTQuMzMtLjI4LjQ0LS4xNC4xMS0uMzIuMTctLjUuMTdoMGMtLjE4LDAtLjM2LS4wNi0uNS0uMTctLjE0LS4xMS0uMjQtLjI3LS4yOC0uNDQtMS41MS02LjU2LTQuNDUtMTYuNS04LjUtMjAuNTYtNC4wNS00LjA2LTEzLjk5LTYuOTgtMjAuNTYtOC40OS0uMTgtLjA0LS4zMy0uMTQtLjQ1LS4yOC0uMTEtLjE0LS4xNy0uMzItLjE3LS41aDBjMC0uMTguMDYtLjM1LjE3LS41LjExLS4xNC4yNy0uMjQuNDQtLjI4LDYuNTYtMS41MSwxNi41LTQuNDUsMjAuNTYtOC40OSw0LjA2LTQuMDUsNi45OC0xMy45OSw4LjUtMjAuNTYuMDQtLjE4LjE0LS4zMy4yOC0uNDUuMTQtLjExLjMxLS4xNy40OS0uMTdoMGMuMTgsMCwuMzYuMDYuNS4xNy4xNC4xMS4yNC4yNy4yOC40NSwxLjUxLDYuNTYsNC40NSwxNi41LDguNSwyMC41NnMxMy45OSw2Ljk4LDIwLjU2LDguNDloLjAxWiIvPjwvc3ZnPg%3D%3D" /></a>
  </p>
  <p>
    <b>Databases</b><br/>
    <a href="#"><img src="https://img.shields.io/badge/-PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-MongoDB-white?style=flat-square&logo=mongodb" /></a>
  </p>
  <p>
    <b>AI and LLMs</b><br/>
    <a href="#"><img src="https://img.shields.io/badge/-OpenAI-412991?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPk9wZW5BSTwvdGl0bGU%2BPHBhdGggZD0iTTIyLjI4MTkgOS44MjExYTUuOTg0NyA1Ljk4NDcgMCAwIDAtLjUxNTctNC45MTA4IDYuMDQ2MiA2LjA0NjIgMCAwIDAtNi41MDk4LTIuOUE2LjA2NTEgNi4wNjUxIDAgMCAwIDQuOTgwNyA0LjE4MThhNS45ODQ3IDUuOTg0NyAwIDAgMC0zLjk5NzcgMi45IDYuMDQ2MiA2LjA0NjIgMCAwIDAgLjc0MjcgNy4wOTY2IDUuOTggNS45OCAwIDAgMCAuNTExIDQuOTEwNyA2LjA1MSA2LjA1MSAwIDAgMCA2LjUxNDYgMi45MDAxQTUuOTg0NyA1Ljk4NDcgMCAwIDAgMTMuMjU5OSAyNGE2LjA1NTcgNi4wNTU3IDAgMCAwIDUuNzcxOC00LjIwNTggNS45ODk0IDUuOTg5NCAwIDAgMCAzLjk5NzctMi45MDAxIDYuMDU1NyA2LjA1NTcgMCAwIDAtLjc0NzUtNy4wNzI5em0tOS4wMjIgMTIuNjA4MWE0LjQ3NTUgNC40NzU1IDAgMCAxLTIuODc2NC0xLjA0MDhsLjE0MTktLjA4MDQgNC43NzgzLTIuNzU4MmEuNzk0OC43OTQ4IDAgMCAwIC4zOTI3LS42ODEzdi02LjczNjlsMi4wMiAxLjE2ODZhLjA3MS4wNzEgMCAwIDEgLjAzOC4wNTJ2NS41ODI2YTQuNTA0IDQuNTA0IDAgMCAxLTQuNDk0NSA0LjQ5NDR6bS05LjY2MDctNC4xMjU0YTQuNDcwOCA0LjQ3MDggMCAwIDEtLjUzNDYtMy4wMTM3bC4xNDIuMDg1MiA0Ljc4MyAyLjc1ODJhLjc3MTIuNzcxMiAwIDAgMCAuNzgwNiAwbDUuODQyOC0zLjM2ODV2Mi4zMzI0YS4wODA0LjA4MDQgMCAwIDEtLjAzMzIuMDYxNUw5Ljc0IDE5Ljk1MDJhNC40OTkyIDQuNDk5MiAwIDAgMS02LjE0MDgtMS42NDY0ek0yLjM0MDggNy44OTU2YTQuNDg1IDQuNDg1IDAgMCAxIDIuMzY1NS0xLjk3MjhWMTEuNmEuNzY2NC43NjY0IDAgMCAwIC4zODc5LjY3NjVsNS44MTQ0IDMuMzU0My0yLjAyMDEgMS4xNjg1YS4wNzU3LjA3NTcgMCAwIDEtLjA3MSAwbC00LjgzMDMtMi43ODY1QTQuNTA0IDQuNTA0IDAgMCAxIDIuMzQwOCA3Ljg3MnptMTYuNTk2MyAzLjg1NThMMTMuMTAzOCA4LjM2NCAxNS4xMTkyIDcuMmEuMDc1Ny4wNzU3IDAgMCAxIC4wNzEgMGw0LjgzMDMgMi43OTEzYTQuNDk0NCA0LjQ5NDQgMCAwIDEtLjY3NjUgOC4xMDQydi01LjY3NzJhLjc5Ljc5IDAgMCAwLS40MDctLjY2N3ptMi4wMTA3LTMuMDIzMWwtLjE0Mi0uMDg1Mi00Ljc3MzUtMi43ODE4YS43NzU5Ljc3NTkgMCAwIDAtLjc4NTQgMEw5LjQwOSA5LjIyOTdWNi44OTc0YS4wNjYyLjA2NjIgMCAwIDEgLjAyODQtLjA2MTVsNC44MzAzLTIuNzg2NmE0LjQ5OTIgNC40OTkyIDAgMCAxIDYuNjgwMiA0LjY2ek04LjMwNjUgMTIuODYzbC0yLjAyLTEuMTYzOGEuMDgwNC4wODA0IDAgMCAxLS4wMzgtLjA1NjdWNi4wNzQyYTQuNDk5MiA0LjQ5OTIgMCAwIDEgNy4zNzU3LTMuNDUzN2wtLjE0Mi4wODA1TDguNzA0IDUuNDU5YS43OTQ4Ljc5NDggMCAwIDAtLjM5MjcuNjgxM3ptMS4wOTc2LTIuMzY1NGwyLjYwMi0xLjQ5OTggMi42MDY5IDEuNDk5OHYyLjk5OTRsLTIuNTk3NCAxLjQ5OTctMi42MDY3LTEuNDk5N1oiLz48L3N2Zz4%3D" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Claude-D97757?style=flat-square&logo=claude&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Ollama-000000?style=flat-square&logo=ollama&logoColor=white" /></a>
  </p>
  <p>
    <b>Homelab and Networking</b><br/>
    <a href="#"><img src="https://img.shields.io/badge/-Unraid-F15A2C?style=flat-square&logo=unraid&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-OpenZFS-2A667F?style=flat-square&logo=openzfs&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Ubiquiti_UniFi-0559C9?style=flat-square&logo=ubiquiti&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Pi--hole-96060C?style=flat-square&logo=pihole&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Nginx_Proxy_Manager-F15833?style=flat-square&logo=nginxproxymanager&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Let%27s_Encrypt-003A70?style=flat-square&logo=letsencrypt&logoColor=white" /></a>
  </p>
  <p>
    <b>Self-Hosted Apps</b><br/>
    <a href="#"><img src="https://img.shields.io/badge/-Home_Assistant-18BCF2?style=flat-square&logo=home-assistant&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Immich-4250AF?style=flat-square&logo=immich&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Mealie-E58325?style=flat-square&logo=mealie&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Plex-EBAF00?style=flat-square&logo=plex&logoColor=black" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Uptime_Kuma-5CDD8B?style=flat-square&logo=uptimekuma&logoColor=black" /></a>
  </p>
  <p>
    <b>Tools and Collaboration</b><br/>
    <a href="#"><img src="https://img.shields.io/badge/-Git-black?style=flat-square&logo=git" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-VS_Code-007ACC?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPlZpc3VhbCBTdHVkaW8gQ29kZTwvdGl0bGU%2BPHBhdGggZD0iTTIzLjE1IDIuNTg3TDE4LjIxLjIxYTEuNDk0IDEuNDk0IDAgMCAwLTEuNzA1LjI5bC05LjQ2IDguNjMtNC4xMi0zLjEyOGEuOTk5Ljk5OSAwIDAgMC0xLjI3Ni4wNTdMLjMyNyA3LjI2MUExIDEgMCAwIDAgLjMyNiA4Ljc0TDMuODk5IDEyIC4zMjYgMTUuMjZhMSAxIDAgMCAwIC4wMDEgMS40NzlMMS42NSAxNy45NGEuOTk5Ljk5OSAwIDAgMCAxLjI3Ni4wNTdsNC4xMi0zLjEyOCA5LjQ2IDguNjNhMS40OTIgMS40OTIgMCAwIDAgMS43MDQuMjlsNC45NDItMi4zNzdBMS41IDEuNSAwIDAgMCAyNCAyMC4wNlYzLjkzOWExLjUgMS41IDAgMCAwLS44NS0xLjM1MnptLTUuMTQ2IDE0Ljg2MUwxMC44MjYgMTJsNy4xNzgtNS40NDh2MTAuODk2eiIvPjwvc3ZnPg%3D%3D" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Postman-FF6C37?style=flat-square&logo=Postman&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Excel-217346?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPk1pY3Jvc29mdCBFeGNlbDwvdGl0bGU%2BPHBhdGggZD0iTTIzIDEuNXEuNDEgMCAuNy4zLjMuMjkuMy43djE5cTAgLjQxLS4zLjctLjI5LjMtLjcuM0g3cS0uNDEgMC0uNy0uMy0uMy0uMjktLjMtLjdWMThIMXEtLjQxIDAtLjctLjMtLjMtLjI5LS4zLS43VjdxMC0uNDEuMy0uN1EuNTggNiAxIDZoNVYyLjVxMC0uNDEuMy0uNy4yOS0uMy43LS4zek02IDEzLjI4bDEuNDIgMi42NmgyLjE0bC0yLjM4LTMuODcgMi4zNC0zLjhINy40NmwtMS4zIDIuNC0uMDUuMDgtLjA0LjA5LS42NC0xLjI4LS42Ni0xLjI5SDIuNTlsMi4yNyAzLjgyLTIuNDggMy44NWgyLjE2ek0xNC4yNSAyMXYtM0g3LjV2M3ptMC00LjV2LTMuNzVIMTJ2My43NXptMC01LjI1VjcuNUgxMnYzLjc1em0wLTUuMjVWM0g3LjV2M3ptOC4yNSAxNXYtM2gtNi43NXYzem0wLTQuNXYtMy43NWgtNi43NXYzLjc1em0wLTUuMjVWNy41aC02Ljc1djMuNzV6bTAtNS4yNVYzaC02Ljc1djNaIi8%2BPC9zdmc%2B" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Trello-0079BF?style=flat-square&logo=Trello&logoColor=white" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Slack-4A154B?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPlNsYWNrPC90aXRsZT48cGF0aCBkPSJNNS4wNDIgMTUuMTY1YTIuNTI4IDIuNTI4IDAgMCAxLTIuNTIgMi41MjNBMi41MjggMi41MjggMCAwIDEgMCAxNS4xNjVhMi41MjcgMi41MjcgMCAwIDEgMi41MjItMi41MmgyLjUydjIuNTJ6TTYuMzEzIDE1LjE2NWEyLjUyNyAyLjUyNyAwIDAgMSAyLjUyMS0yLjUyIDIuNTI3IDIuNTI3IDAgMCAxIDIuNTIxIDIuNTJ2Ni4zMTNBMi41MjggMi41MjggMCAwIDEgOC44MzQgMjRhMi41MjggMi41MjggMCAwIDEtMi41MjEtMi41MjJ2LTYuMzEzek04LjgzNCA1LjA0MmEyLjUyOCAyLjUyOCAwIDAgMS0yLjUyMS0yLjUyQTIuNTI4IDIuNTI4IDAgMCAxIDguODM0IDBhMi41MjggMi41MjggMCAwIDEgMi41MjEgMi41MjJ2Mi41Mkg4LjgzNHpNOC44MzQgNi4zMTNhMi41MjggMi41MjggMCAwIDEgMi41MjEgMi41MjEgMi41MjggMi41MjggMCAwIDEtMi41MjEgMi41MjFIMi41MjJBMi41MjggMi41MjggMCAwIDEgMCA4LjgzNGEyLjUyOCAyLjUyOCAwIDAgMSAyLjUyMi0yLjUyMWg2LjMxMnpNMTguOTU2IDguODM0YTIuNTI4IDIuNTI4IDAgMCAxIDIuNTIyLTIuNTIxQTIuNTI4IDIuNTI4IDAgMCAxIDI0IDguODM0YTIuNTI4IDIuNTI4IDAgMCAxLTIuNTIyIDIuNTIxaC0yLjUyMlY4LjgzNHpNMTcuNjg4IDguODM0YTIuNTI4IDIuNTI4IDAgMCAxLTIuNTIzIDIuNTIxIDIuNTI3IDIuNTI3IDAgMCAxLTIuNTItMi41MjFWMi41MjJBMi41MjcgMi41MjcgMCAwIDEgMTUuMTY1IDBhMi41MjggMi41MjggMCAwIDEgMi41MjMgMi41MjJ2Ni4zMTJ6TTE1LjE2NSAxOC45NTZhMi41MjggMi41MjggMCAwIDEgMi41MjMgMi41MjJBMi41MjggMi41MjggMCAwIDEgMTUuMTY1IDI0YTIuNTI3IDIuNTI3IDAgMCAxLTIuNTItMi41MjJ2LTIuNTIyaDIuNTJ6TTE1LjE2NSAxNy42ODhhMi41MjcgMi41MjcgMCAwIDEtMi41Mi0yLjUyMyAyLjUyNiAyLjUyNiAwIDAgMSAyLjUyLTIuNTJoNi4zMTNBMi41MjcgMi41MjcgMCAwIDEgMjQgMTUuMTY1YTIuNTI4IDIuNTI4IDAgMCAxLTIuNTIyIDIuNTIzaC02LjMxM3oiLz48L3N2Zz4%3D" /></a>
    <a href="#"><img src="https://img.shields.io/badge/-Zoom-2D8CFF?style=flat-square&logo=zoom&logoColor=white" /></a>
  </p>


  <!--  GitHub Stats  -->
  <h2>GitHub Stats 📊</h2>
  <p>
    <img height="165" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=tjpreston96&show_icons=true&theme=dark&hide_border=true" />
    <img height="165" alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tjpreston96&langs_count=6&layout=compact&theme=dark&hide_border=true" />
  </p>
 </div>

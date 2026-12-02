# lecture-notes

A personal Chinese lecture-notes reading site generated with [lecture-to-notes](https://github.com/ysyecust/lecture-to-notes). Read the reflowable web article or the original PDF on GitHub Pages.

[![Course library](https://img.shields.io/github/actions/workflow/status/wngzwng/lecture-notes/pages.yml?label=site)](https://github.com/wngzwng/lecture-notes/actions/workflows/pages.yml)
[![License GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

[**Read online →**](https://wngzwng.github.io/lecture-notes/) · [中文](README.md)

This catalog contains personal notes, GAMES001 Mathematics in Computer Graphics, MIT Missing Semester 2026, KK's snowboard skill system, Northeastern University's Ice Skating Course, Jimei University's Badminton Course, Harbin Institute of Technology's Alpine Skiing Course, Yantai Learning Platform's Snowboard Classroom, Huang Jialan's Beginner Snowboard Course, 长路Pye's lecture How to Master All Programming Languages at Once, and Hermes的知识库's Root-Map series 《词根地图系列》 (currently 11 courses and collections, 89 lectures, and 2,073 lecture pages).

- Course: 个人笔记
- Course: GAMES001 图形学中的数学 (16 lectures, [Bilibili BV1MF4m1V7e3](https://www.bilibili.com/video/BV1MF4m1V7e3/))
- Course: MIT Missing Semester 2026 (9 lectures, [YouTube playlist](https://www.youtube.com/playlist?list=PLyzOVJj3bHQunmnnTXrNbZnBaCA-ieK4L))
- Course: KK的单板技能体系 (1 lecture, [Bilibili BV1sXyEzREEf](https://www.bilibili.com/video/BV1sXyEzREEf/))
- Course: 东北大学《滑冰教程》 (10 lectures, [Bilibili BV1yf4y1k7d4](https://www.bilibili.com/video/BV1yf4y1k7d4/))
- Course: 集美大学《羽毛球精品课》 (33 lectures, [Bilibili BV1NHaH6nE1i](https://www.bilibili.com/video/BV1NHaH6nE1i/))
- Course: 哈尔滨工业大学《高山滑雪》 (10 lectures, [Bilibili BV1zL4y137GZ](https://www.bilibili.com/video/BV1zL4y137GZ/))
- Course: 单板滑雪课堂 (1 lecture, [Bilibili BV1iS4y1C7Qq](https://www.bilibili.com/video/BV1iS4y1C7Qq/))
- Course: 黄嘉蓝《单板初级教程》 (1 lecture, [Bilibili BV1FN4y177Sm](https://www.bilibili.com/video/BV1FN4y177Sm/))
- Course: 长路Pye《如何一次性掌握所有编程语言》 (1 lecture, [Bilibili BV1Fpgbz4EvN](https://www.bilibili.com/video/BV1Fpgbz4EvN/))
- Course: Hermes的知识库《词根地图系列》 (4 lectures, [Bilibili BV1zXsp6aEmp](https://www.bilibili.com/video/BV1zXsp6aEmp/))
- Lecture: [The Rubik's cube is secretly linear algebra](https://wngzwng.github.io/lecture-notes/reader.html?id=my-notes-the-rubik-s-cube-is-secretly-linear-algebra-167bbe2c) ([YouTube source](https://www.youtube.com/watch?v=kRrK4VJBf2s))

## Local preview

Requires Python 3, pandoc, qpdf, python3-bs4, ImageMagick, and Node.js.

```bash
npm ci
PYTHONPATH=. python3 -m scripts.build_site --root . --output _site --generated-at "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
python3 -m http.server 8080 --directory _site
```

Open <http://127.0.0.1:8080/>.

## Deployment

A push to `main` runs `.github/workflows/pages.yml` on a GitHub-hosted Ubuntu runner, builds `_site`, and deploys it to GitHub Pages at <https://wngzwng.github.io/lecture-notes/>. In the repository settings, set the Pages source to **GitHub Actions** (do not publish the `docs/` folder from a branch).

## License and credit

This repository is released under [GPL-3.0](LICENSE). The site framework, build scripts, and reader come from [ysyecust/lecture-to-notes](https://github.com/ysyecust/lecture-to-notes). Lecture copyright remains with the original authors; materials here are for study and research only.

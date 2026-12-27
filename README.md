<!-- TANA-LAB-BRAND-V2-START -->
<p align="center">
  <img src="https://raw.githubusercontent.com/tareknahas85-star/tareknahas85-star/main/assets/banners/hush.png" alt="Hush — TaNa Lab" width="100%">
</p>

<p align="center">
  <a href="https://github.com/tareknahas85-star"><img src="https://img.shields.io/badge/TaNa_Lab-Open_Source-0B192C?style=for-the-badge&logo=github&logoColor=00B4D8" alt="TaNa Lab"></a>
  <a href="https://www.youtube.com/playlist?list=PLSWzjjKqjh0U"><img src="https://img.shields.io/badge/YouTube-Playlist-F15A24?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube Playlist"></a>
  <a href="https://github.com/tareknahas85-star/Hush/releases/latest"><img src="https://img.shields.io/badge/Download-Hush_App-00B4D8?style=for-the-badge&logo=github&logoColor=white" alt="Latest Release"></a>
</p>
<!-- TANA-LAB-BRAND-V2-END -->

<div align="center">

# block-number-data

**لستة أرقام السبام المشتركة لتطبيق [Hush](https://github.com/tareknahas85-star/Hush).**

*The shared spam-number list for the [Hush](https://github.com/tareknahas85-star/Hush) call blocker.*

[![License: MIT](https://img.shields.io/badge/license-MIT-D84A32.svg)](LICENSE)

</div>

---

## 🇸🇾 بالعربي

هي لستة أرقام السبام لتطبيق **[Hush](https://github.com/tareknahas85-star/Hush)**. التطبيق بينزّلها مرة كل يوم، وبعدها بيشتغل بلا نت.

- `version.txt`: سطر واحد فيه رقم النسخة (متل `2026-11-06`). غيّرو كل ما تعدّل اللستة، وإلا التطبيق ما بينزّل الجديدة.
- `spamdb.csv`: كل سطر رقم: `number,category,negative,positive,neutral,name`
- السطور اللي بتبلّش بـ`#` بيتجاهلها التطبيق.

> هلأ اللستة فيها رقم تجربة واحد بس (`+000000000000`)، ومو رقم حقيقي.

---

## 🇬🇧 In English

Spam-number list for the **[Hush](https://github.com/tareknahas85-star/Hush)** call blocker. The app downloads it once a day and works offline after that.

| File | What it is |
|---|---|
| `version.txt` | One line: the list version (e.g. `2026-11-06`). Change it whenever you edit the list, or the app won't download the new one. |
| `spamdb.csv` | One number per line: `number,category,negative,positive,neutral,name` |

Lines starting with `#` are ignored. Numbers can have spaces or dashes; the app keeps digits and a leading `+`.

```csv
number,category,negative,positive,neutral,name
+963111234567,telemarketing,12,0,1,Example Co
```

> The current list only has one test entry (`+000000000000`), which isn't a real number.

---

## Contribute · ساهم معنا

Want to help? Read [CONTRIBUTING.md](CONTRIBUTING.md). Questions or ideas are welcome in [Discussions](../../discussions).

بدك تساعد؟ اقرا [CONTRIBUTING.md](CONTRIBUTING.md). أي سؤال أو فكرة احكيها بـ [Discussions](../../discussions).

## License · الرخصة

MIT © 2026 Tarek Nahas — see [LICENSE](LICENSE).

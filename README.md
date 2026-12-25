<div align="center">

<img src="assets/banner.png" alt="company-brief: A one-page company brief for your interview, written from the angle of your role." width="100%">

# 🏢 company-brief

**A one-page company brief for your interview, written from the angle of your role.**

[![License: MIT](https://img.shields.io/badge/license-MIT-ffd54a)](LICENSE)
![Claude skill](https://img.shields.io/badge/Claude-skill-0f1a2e)
[![Stars](https://img.shields.io/github/stars/yaswanthkumarp21/company-brief?style=flat)](https://github.com/yaswanthkumarp21/company-brief/stargazers)

[**Install**](#install) · [Testing](#testing-and-limits) · [More MBA skills](https://github.com/yaswanthkumarp21/mba-skills)

</div>

> Brief me on Asian Paints for a marketing interview

<div align="center">
<a href="examples/Asian-Paints-marketing.pdf"><img src="assets/company-brief.png" width="560" alt="One-page Asian Paints brief for a marketing interview"></a>
</div>

## What you get

- Key numbers and recent news, with what to say about each
- Rivals, likely questions, and questions you can ask
- A separate file showing where every number came from
- A different page for consulting, finance, marketing and strategy roles

**Sample:** [PDF](examples/Asian-Paints-marketing.pdf) · [its sources](examples/Asian-Paints-marketing-sources.md). Researched on 25 Dec 2026, so figures are out of date after a while. It is not investment advice and is not linked to the company.

## How to use it

Name the company and the role. Attach the job description or your CV if you have them.

## Install

This is a standalone skill. You do not need any other skill with it.

**Claude Code**, in a terminal:

```bash
git clone https://github.com/yaswanthkumarp21/company-brief.git ~/.claude/skills/company-brief
```

On Windows PowerShell:

```powershell
git clone https://github.com/yaswanthkumarp21/company-brief.git "$HOME\.claude\skills\company-brief"
```

<details>
<summary><b>Or install it as a plugin</b></summary>

```bash
claude plugin marketplace add yaswanthkumarp21/company-brief
claude plugin install company-brief@company-brief
```

</details>

<details>
<summary><b>claude.ai or the Claude desktop app</b></summary>

Click **Code → Download ZIP** at the top of this page, then upload the ZIP under **Skills** in Claude's settings. Code execution must be turned on. The skill was built and tested in Claude Code; it has not been tested on claude.ai.

</details>

**Needs:** Python 3.9 or newer, and Chrome, Edge or Chromium.

```bash
python -m pip install pymupdf
```

## Testing and limits

- **Tested:** 37 break tests pass, plus briefs on 4 real companies.
- **Not yet tested:** A number copied wrongly from its source would still pass the check.
- Check the figures before you quote them. Claude can be wrong, so check the output.

## More MBA skills

Each one is separate: [case-annotate](https://github.com/yaswanthkumarp21/case-annotate) · [resume-tailor](https://github.com/yaswanthkumarp21/resume-tailor) · [mba-ai-exam-blueprint](https://github.com/yaswanthkumarp21/mba-ai-exam-blueprint)

## Feedback and license

Found a bug? [Open an issue](https://github.com/yaswanthkumarp21/company-brief/issues). If it saved you an evening, a star helps other students find it.

No code was copied. Ideas adapted from open-source work are listed in [CREDITS.md](CREDITS.md). [MIT](LICENSE) license.

# Divergence Engine — Instruction archive inventory

**Prepared:** 26 November 2026  
**Primary extraction source:** `Divergence Engine - full GPT build history.docx`  
**Cross-reference:** `divergence_engine_version_history.md` (uploaded backup and previously inspected GitHub history)  
**Status:** Deployment-copy verification completed for v0.49.4, v0.49.5 and v0.49.6; V4.4.1 identity confirmed; other historical text not independently compared. Information gathering concluded by researcher.

## Extracted instruction blocks

The Word document contains 16 Heading 1 sections. The researcher reports 15 separately saved and named GPTs; the 15 descriptions recorded in [gpt-platform-record.md](gpt-platform-record.md) cover V1.1 onward, including the GPT named V4.4 containing V4.4.1. V1 is present in the Word archive but is not among the reported surviving descriptions. Section headings below are the exact Word headings, not independently verified GPT names. The files preserve the body text beneath each heading, including apparent commentary, original punctuation, literal list markers and internal blank lines. Leading/trailing empty paragraphs are omitted. Word typography and page layout are not reproduced. Use the raw Markdown/source view when comparing or copying instructions. Equivalence is established only for the three directly compared builds described below.

| Instruction label | Word section heading | Extracted file | Notes |
|---|---|---|---|
| V1 | Brainstorm V1: Divergence Engine | [DE_V1.md](../instructions/historical/DE_V1.md) | Present in Word archive. |
| V1.1 | Brainstormer: Divergence Engine v1.1 | [DE_V1.1.md](../instructions/historical/DE_V1.1.md) | Present in Word archive. |
| V3 | Brainstormer: Divergence Engine v3 | [DE_V3.md](../instructions/historical/DE_V3.md) | Present in Word archive. |
| V4 | Brainstormer: Divergence Engine v4 | [DE_V4.md](../instructions/historical/DE_V4.md) | Present in Word archive. |
| V4.4.1 | Brainstormer: Divergence Engine v4.4 | [DE_V4.4.1.md](../instructions/historical/DE_V4.4.1.md) | Outer heading V4.4; internal title V4.4.1 confirmed in surviving GPT by researcher on 26 November 2026. Apparent commentary retained; full text not independently compared. |
| V4.5 | Brainstormer v4.5 Divergence Engine | [DE_V4.5.md](../instructions/historical/DE_V4.5.md) | Present in Word archive. |
| V4.6 | Brainstormer v4.6: Divergence Engine | [DE_V4.6.md](../instructions/historical/DE_V4.6.md) | Apparent commentary retained. |
| V4.7 | Brainstormer v4.7: Divergence Engine | [DE_V4.7.md](../instructions/historical/DE_V4.7.md) | Present in Word archive. |
| V4.8 | Divergence Engine V4.8 | [DE_V4.8.md](../instructions/historical/DE_V4.8.md) | Present in Word archive. |
| v0.49 | Divergence Engine v0.49 | [DE_v0.49.md](../instructions/historical/DE_v0.49.md) | Present in Word archive. |
| v0.49.1 | Divergence Engine v0.49.1 | [DE_v0.49.1.md](../instructions/historical/DE_v0.49.1.md) | Present in Word archive. |
| v0.49.2 | Divergence Engine 0.49.2 | [DE_v0.49.2.md](../instructions/historical/DE_v0.49.2.md) | Present in Word archive. |
| v0.49.3 | Divergence Engine v0.49.3 | [DE_v0.49.3.md](../instructions/historical/DE_v0.49.3.md) | Present in Word archive. |
| v0.49.4 | Divergence Engine v0.49.4 | [DE_v0.49.4_ChatGPT_WordArchive.md](../instructions/DE_v0.49.4_ChatGPT_WordArchive.md) | Verified against direct GPT copy; do not overwrite existing formatted GitHub file. |
| v0.49.5 | Divergence Engine V0.49.5 supervisor copy | [DE_v0.49.5_ChatGPT.md](../instructions/DE_v0.49.5_ChatGPT.md) | Verified against direct GPT copy; first-time-user note retained. |
| v0.49.6 | Divergence Engine v0.49.6 - Evaluation Build | [DE_v0.49.6_ChatGPT.md](../instructions/DE_v0.49.6_ChatGPT.md) | Verified against direct GPT copy; internal title Supervisor Edition. |

## Versions documented but not separately extracted

| Version | Status / action |
|---|---|
| Pre-V1 | Exploratory dialogue; no formal instruction set reported. |
| Ghost V2 | No full set in Word archive; history describes transitional experiments. |
| V4.1 | History states full set preserved; not separately present in Word archive. Full set not located during archival review; no reconstruction planned. |
| V4.2 | History describes incremental edits; not separately present. |
| V4.3 | History describes incremental edits; not separately present. |
| V4.4 | Word section bears this name but internal instruction title is V4.4.1. Researcher confirmed surviving GPT named V4.4 contains V4.4.1. Original pre-patch V4.4 text not located. |
| v0.49.4c | Claude adaptation already archived on GitHub; not part of Word extraction. |

## Verification notes

- The researcher reports the Word instruction sets match those stored in the GPTs, and considers further individual checking unnecessary. Exact extracted-text matches established for v0.49.4, v0.49.5 and v0.49.6 only; V4.4.1 identity confirmed separately.
- The existing GitHub `DE_v0.49.4_ChatGPT.md` has added research metadata, Markdown formatting, capitalisation and quotation differences, and a cleaned duplicate step number. The Word copy is retained separately to avoid overwriting it. No exhaustive automated comparison against GitHub was performed.
- The Word archive explicitly labels v0.49.5 as a supervisor copy and notes smoother onboarding for first-time users, including students and supervisors. v0.49.6 adds persistent experience modes (Advanced, Intermediate, Introductory) and a session summary module. The researcher recalls the aim was independent use without their guidance; efficacy is not established by the instruction text alone.
- Apparent appended commentary in V4.4.1 and V4.6 is retained, not treated as verified deployed instruction text. No removal or reconstruction undertaken.
- No missing build has been reconstructed. No original document or GitHub file has been changed.

## Direct GPT copy verification — 26 November 2026

The researcher supplied separate Word documents copied directly from the GPTs. Instruction paragraphs (after the Instructions heading) were joined with LF newlines, with leading/trailing empty paragraphs omitted. All three resulting texts match the corresponding extracted Markdown files character for character. Word typography and underlying platform settings were not compared.

| GPT name | Description (verbatim) | Source file | Result |
|---|---|---|---|
| Divergence Engine v0.49.4 | (Incremental experimental build in the 0.xx beta scale leading to v1.0) | `Divergence Engine - GPT v0.49.4.docx` | Exact extracted-text match |
| Divergence Engine v0.49.5 Supervisor copy | Slightly modified GPT for easier use | `Divergence Engine - GPT v0.49.5(1).docx` | Exact extracted-text match |
| Divergence Engine v0.49.6 Evaluation Build | Brainstorming GPT to produce idea sparks. Research experiment to explore divergent thinking and LLMs. Released for review. Updated onboarding process for first-time users. | `Divergence Engine - GPT v0.49.6.docx` | Exact extracted-text match |

## Archival closure — 26 November 2026

The researcher checked the surviving GPTs and recorded the descriptions and common capabilities in [gpt-platform-record.md](gpt-platform-record.md). No further individual configuration screenshots or conversation starter records are planned; these were assessed as not methodologically necessary. Historical instruction blocks remain unchanged.

# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-attribute.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-attribute.c`
Purpose: Tests which globals receive the AIX `"toc-data"` IR attribute under `-mtocdata`.

Important symbols/configuration: Globals `g`–`p` cover scalar sizes, string pointers, alignment, custom sections, TLS, incomplete externs. `func_a`, `func_b`, `getAddress` keep symbols referenced.

Dependencies: AIX/XCOFF target, `-mtocdata`.

Integration role: Verifies front-end filtering and attribute attachment for TOC-placement candidates.

Risks: Eligibility depends on pointer size, alignment, section/TLS/incomplete-type rules, and differs between 32-bit and 64-bit for pointer-sized objects like `i`.

Study notes: In 64-bit mode, some globals get `#0` while oversized/aligned/section/TLS cases intentionally do not.

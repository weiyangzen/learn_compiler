# Research: sources/llvm-project/clang/test/Sema/warn-deprecated-non-prototype.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-deprecated-non-prototype.c`
- Purpose: comprehensive test of deprecation diagnostics for non-prototype declarations/definitions and calls in pre-C23 C.
- Important symbols: old-style declarations, K&R definitions (`func`, `one_more`, `GH58181`), typedef `fp`, pragma-based diagnostic suppression, and call-site coverage.
- Dependencies/integration: verified both with default warnings and with `-Wstrict-prototypes`; checks interactions with C23 semantics, builtin exceptions, and later prototype-providing definitions.
- Risks/study notes: this file is about warning policy granularity and duplicate-diagnostic avoidance as much as about old-style C syntax.

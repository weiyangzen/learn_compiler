# Research: sources/llvm-project/clang/test/Parser/declspec-supported.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/declspec-supported.c`
- Purpose: positive counterpart proving `__declspec` parses cleanly when `-fms-extensions` or `-fdeclspec` is enabled.
- Key details: covers `__declspec(naked)` on a function and `__declspec(property(...))` on a field, with `expected-no-diagnostics`.
- Integration/risk/study notes: ensures the previous recovery test is a feature gate, not a syntax bug.

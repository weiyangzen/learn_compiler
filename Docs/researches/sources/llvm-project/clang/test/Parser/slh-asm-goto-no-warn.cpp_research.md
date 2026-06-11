# Research: sources/llvm-project/clang/test/Parser/slh-asm-goto-no-warn.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/slh-asm-goto-no-warn.cpp`
- Purpose: confirms `-Wno-slh-asm-goto` suppresses the speculative-load-hardening warning for `asm goto`.
- Key details: a single `__asm goto` in `f` should produce no diagnostics under `-mspeculative-load-hardening`.
- Integration/risk/study notes: warning-control regression.

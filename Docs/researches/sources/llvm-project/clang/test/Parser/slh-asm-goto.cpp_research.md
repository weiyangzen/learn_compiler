# Research: sources/llvm-project/clang/test/Parser/slh-asm-goto.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/slh-asm-goto.cpp`
- Purpose: baseline warning test for `asm goto` under speculative load hardening.
- Key details: same construct as above, but expects the warning that SLH does not protect such functions.
- Integration/risk/study notes: warning emission policy check.

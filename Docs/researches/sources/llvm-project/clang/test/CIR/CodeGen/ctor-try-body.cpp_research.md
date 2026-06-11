# Research: sources/llvm-project/clang/test/CIR/CodeGen/ctor-try-body.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/ctor-try-body.cpp`
Verifies that a constructor `try` body wraps base construction, member initialization, and body statements in one CIR `cir.try` region for `HasThings : Base`, with EH cleanup via `cir.begin_catch`/`cir.end_catch` and `__cxa_*` in lowered LLVM. Main risk is ABI-sensitive EH shape drift: the test explicitly tolerates LLVM/OGCG differences in normal catch lowering and focuses on preserving the constructor-init/body-in-try structure.

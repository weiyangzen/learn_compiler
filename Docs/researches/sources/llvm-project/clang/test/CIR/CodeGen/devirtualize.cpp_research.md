# Research: sources/llvm-project/clang/test/CIR/CodeGen/devirtualize.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/devirtualize.cpp`
Checks when CIR can devirtualize calls: direct calls for final-class destructor/method cases, but vtable dispatch for covariant returns or cross-class/multi-base cases. The integration role is optimizer-adjacent semantic lowering at `-O0`, with the main risk being over-aggressive devirtualization when ABI-adjusted return or base identity differs.

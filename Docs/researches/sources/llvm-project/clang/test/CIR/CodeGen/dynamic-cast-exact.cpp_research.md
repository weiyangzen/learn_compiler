# Research: sources/llvm-project/clang/test/CIR/CodeGen/dynamic-cast-exact.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/dynamic-cast-exact.cpp`
Optimized dynamic-cast lowering for exact/always-known cases, avoiding `__dynamic_cast` in favor of direct vptr equality tests and fixed offsets. Important symbols are `Derived final`, `B final : Offset, A`, `__cxa_bad_cast`, and the hard-coded `-8` secondary-base adjustment; this is highly ABI-sensitive and only valid when exact-type reasoning holds.

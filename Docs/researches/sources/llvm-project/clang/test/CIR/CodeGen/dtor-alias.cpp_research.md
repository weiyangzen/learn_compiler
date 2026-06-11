# Research: sources/llvm-project/clang/test/CIR/CodeGen/dtor-alias.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/dtor-alias.cpp`
Checks normal destructor aliasing (`B`: `D1 -> D2`) and the separate RAUW path for an inline trivial destructor (`Struk`) where only `D2` remains. Integration-wise this is about symbol canonicalization and callsite stability, with the risk split between alias emission and direct call rewriting.

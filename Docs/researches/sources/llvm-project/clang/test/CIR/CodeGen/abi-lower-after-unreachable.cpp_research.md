# Research: sources/llvm-project/clang/test/CIR/CodeGen/abi-lower-after-unreachable.cpp

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/abi-lower-after-unreachable.cpp`
Purpose: ensures CIR C++ ABI lowering still transforms PMF handling after an earlier `unreachable`. Symbols/config: `Base1`, `Base2`, `Derived`, `PMFTy`, failed `dynamic_cast<Derived &>`, `cir.get_method` before/after lowering. Deps/integration: CIR pipeline ordering, exception ABI call `__cxa_bad_cast`, member-function-pointer lowering. Risks/study notes: regression surface is pass ordering after dead control-flow.

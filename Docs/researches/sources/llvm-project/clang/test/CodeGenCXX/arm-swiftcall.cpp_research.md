# Research: sources/llvm-project/clang/test/CodeGenCXX/arm-swiftcall.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm-swiftcall.cpp`
- Purpose: Tests Swift calling-convention lowering on a convenient 32-bit target for C++ aggregates and empty structs.
- Key points: the `TEST(TYPE)` macro generates return/take/call triplets; checks cover empty structs, a nontrivial mixed aggregate split into scalar returns/params, and an indirect-by-address case for a type with a destructor. Risks/study notes: RISC-V runs are parse-only; the real lowering assertions are ARM-specific.

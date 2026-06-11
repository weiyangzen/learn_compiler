# Research: sources/llvm-project/clang/lib/CodeGen/Targets/LoongArch.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/LoongArch.cpp`
- Purpose: LoongArch ABI lowering with GAR/FAR tracking, FAR-eligible struct flattening, custom varargs, and LA64 sign-extension quirks.
- Important symbols: `GRLen`, `FRLen`, `detectFARsEligibleStructHelper`, `detectFARsEligibleStruct`, `coerceAndExpandFARsEligibleStruct`, `classifyArgumentType`, `classifyReturnType`, `extendType`.
- Dependencies/integration: depends on record layout walking, C++ base classes, empty-record handling, `getRecordArgABI`, floating-point ABI width, and `emitVoidPtrVAArg`. Return logic reuses argument rules with 2 GAR / 2 FAR budget.
- Risks/study notes: struct flattening has many exclusions: unions, non-trivial C++ records, non-empty arrays of empty C++ records, oversized integer/float fields, and bitfield normalization. LA64 requires unsigned 32-bit integers to be sign-extended, which is counterintuitive and easy to miss.

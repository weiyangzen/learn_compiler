# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bit-cast.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bit-cast.cpp`
- Purpose: C++20 `__builtin_bit_cast` coverage across scalar, aggregate, array, and rvalue cases on AArch64, with explicit comparison between LLVM via CIR and direct LLVM.
- Important symbols: `test_scalar`, `test_aggregate_to_scalar`, `test_aggregate_record`, `test_aggregate_array`, `test_scalar_to_aggregate`, `test_array`, `test_rvalue_aggregate`; CIR uses either pointer bitcasts + loads for scalar-size-compatible cases or `cir.libc.memcpy` for aggregate materialization.
- Dependencies/integration/risk/study notes: integration relies on type-size equality and ABI-sensitive return lowering; the file documents known divergence where CIR and direct LLVM return signatures differ for aggregate returns, so study it as both builtin coverage and a record of outstanding calling-convention work.

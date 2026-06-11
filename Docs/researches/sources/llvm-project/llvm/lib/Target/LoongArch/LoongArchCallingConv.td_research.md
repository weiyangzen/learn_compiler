# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchCallingConv.td

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchCallingConv.td`
Defines callee-saved register sets rather than full argument-lowering rules. The key symbols are `CSR_ILP32S_LP64S`, `CSR_ILP32F_LP64F`, `CSR_ILP32D_LP64D`, `CSR_NoRegs`, `CSR_NoneRegs`, and `CSR_MostRegs`, covering integer-only and FP-preserving variants plus special masks. Integration role is downstream use by register info / calling-convention lowering; risk is low, but these masks are ABI-critical and must match frame lowering and prologue/epilogue logic.

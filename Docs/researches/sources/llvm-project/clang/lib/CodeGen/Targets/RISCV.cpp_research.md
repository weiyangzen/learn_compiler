# Research: sources/llvm-project/clang/lib/CodeGen/Targets/RISCV.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/RISCV.cpp`
- Purpose: RISC-V ABI lowering with GPR/FPR budget tracking, EABI differences, FP-eligible struct flattening, vector-length-specific calling convention support, and interrupt attrs.
- Important symbols: `XLen`, `FLen`, `NumArgGPRs`, `detectFPCCEligibleStructHelper`, `detectVLSCCEligibleStruct`, `coerceAndExpandFPCCEligibleStruct`, `coerceVLSVector`, `classifyArgumentType`, `classifyReturnType`, `extendType`, `createCoercedLoad`, `createCoercedStore`.
- Dependencies/integration: depends on calling-conv IDs `CC_RISCVVLSCall_*`, RISC-V target features (`zvfhmin`, `zvfbfmin`, `zve32f`, `zve64d`, `zve64x`), RVV scalable/vector-tuple target types, and function attrs like `"hw-shadow-stack"` and `"interrupt"`.
- Risks/study notes: this is one of the most complex target ABIs here. Fixed-length RVV vectors can be retyped into scalable vectors or tuple target-ext types, and custom load/store logic reconstructs values. EABI RV32 intentionally relaxes some register-pair alignment to match current GCC behavior, marked as potentially temporary.

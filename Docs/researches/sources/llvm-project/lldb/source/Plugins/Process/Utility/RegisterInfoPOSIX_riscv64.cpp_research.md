# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_riscv64.cpp

## Purpose
This file implements dynamic POSIX RISC-V64 register metadata. It starts with a GPR table and optionally appends FP register metadata depending on supplied flags.

## Important APIs/data structures
Offset macros compute 8-byte GPR and FPR positions. Including `RegisterInfos_riscv64.h` provides separate static arrays for GPR and FPR entries. `g_gpr_regnums_riscv64` describes the GPR set, while `g_reg_set_gpr_riscv64` and `g_reg_set_fpr_riscv64` are set templates. `m_register_infos` and `m_register_sets` are the active dynamic table/set containers.

## Control flow
The constructor accepts only `llvm::Triple::riscv64`, calls `AddRegSetGP()`, then calls `AddRegSetFP()` when `eRegsetMaskFP` is set. `AddRegSetGP()` copies the static GPR table and records the GPR range. `AddRegSetFP()` appends FPR entries, builds a register-number collection relative to the appended offset, points the FPR set at that collection, and records the FP range. Queries return vector sizes/data and use the range map or FP collection for classification.

## Dependencies
It includes `RegisterInfoPOSIX_riscv64.h`, LLDB flags/defines, LLVM compiler helpers, and `RegisterInfos_riscv64.h`.

## Integration points
Native RISC-V64 register contexts use this class to align register enumeration with actual target FP support. The dynamic append structure is suitable for future optional register groups.

## Risks
The implementation uses `memcpy` into `std::vector<RegisterInfo>` storage, so static source arrays must have exactly the expected sizes. FP register numbers are assigned as appended indices rather than architectural enum values, making set membership depend on construction order. Offsets for future non-FP optional sets would need adjustment if GPR+VPR without FPR is supported.

## Test/build signals
Static assertions validate GPR array length. Runtime tests should check GPR-only register count, GPR+FP count, FPR set register numbers, `IsFPReg()`, and invalid machine assertion behavior.

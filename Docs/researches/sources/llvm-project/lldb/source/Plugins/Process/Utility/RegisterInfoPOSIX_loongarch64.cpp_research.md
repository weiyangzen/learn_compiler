# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_loongarch64.cpp

## Purpose
This file implements POSIX LoongArch64 register metadata. It binds the static LoongArch64 `RegisterInfo` table and defines the four exposed register sets: GPR, FPR, LSX, and LASX.

## Important APIs/data structures
Offset macros compute GPR, FPR, FCC, FCSR, LSX, and LASX positions within the combined register context. `REG_CONTEXT_SIZE` covers all four blocks. Including `RegisterInfos_loongarch64.h` emits `g_register_infos_loongarch64` and register-number ranges. Static register-number arrays enumerate each set and terminate with `LLDB_INVALID_REGNUM`. `g_reg_sets_loongarch64` names the sets.

## Control flow
Static helper methods switch on `llvm::Triple::loongarch64` and assert for unsupported machines. The constructor stores the selected table pointer and count. `GetRegisterSetFromRegisterIndex()` range-checks the register number against GPR, FPR, LSX, and LASX ranges; `GetRegisterSet()` bounds-checks set indexes.

## Dependencies
It includes `RegisterInfoPOSIX_loongarch64.h`, LLDB `Flags` and defines, LLVM compiler helpers, and `RegisterInfos_loongarch64.h`.

## Integration points
Native LoongArch64 register contexts use this metadata to read blocks and present register sets. The table integrates LLDB register numbers with DWARF numbers from the included LoongArch utility header.

## Risks
The unused constructor `flags` parameter may mislead callers into expecting feature-gated LSX/LASX support. `FCC_OFFSET` and `FCSR_OFFSET` are hand-computed around packed 1-byte FCC fields; any FPR struct change must update these macros.

## Test/build signals
Static assertions verify set-list sizes. Runtime tests should confirm that each register range maps to the expected set and that offsets for fcc/fcsr, LSX, and LASX match the struct layout.

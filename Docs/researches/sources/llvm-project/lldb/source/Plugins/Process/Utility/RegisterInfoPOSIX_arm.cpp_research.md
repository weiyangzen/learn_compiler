# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_arm.cpp

## Purpose
This file implements POSIX ARM register metadata and register-set grouping. It binds the static `g_register_infos_arm` table to ARM targets and defines GPR, FPU, and optional TLS register sets.

## Important APIs/data structures
Offset macros compute positions for GPR, FPU, fpscr, TLS, exception, and debug registers. `DECLARE_REGISTER_INFOS_ARM_STRUCT` includes `RegisterInfos_arm.h`, which emits the register enum and `g_register_infos_arm`. Static arrays list GPR register numbers, FPU/NEON register numbers, and TLS register numbers. `g_reg_sets_arm` names the exposed sets.

## Control flow
Construction calls helper functions that switch on `target_arch.GetMachine()` and accept `llvm::Triple::arm`. `GetRegisterSetCount()` returns two sets by default or three when `m_has_tls_reg` is true. `GetRegisterSetFromRegisterIndex()` uses register-number ranges to map GPRs, FPU registers, and TLS. `GetRegisterSet()` bounds-checks the requested set index.

## Dependencies
It depends on `RegisterInfoPOSIX_arm.h`, LLDB defines, LLVM compiler helpers for `offsetof`, and `RegisterInfos_arm.h`.

## Integration points
This class is the metadata side for POSIX ARM native register contexts. Its register arrays are used by UI/protocol register-set enumeration and by code that reads or writes groups of registers.

## Risks
The implementation asserts on unsupported machines, so callers must select it only for ARM. The FPU range includes s, d, q, and fpscr entries; incorrect enum order would break set membership. TLS is hidden unless explicitly requested, which protects unsupported callers but can hide thread-pointer data if the flag is omitted.

## Test/build signals
Static assertions verify register-set array lengths. Runtime tests should check register count equals the included table size, TLS set visibility, and invalid set lookups returning null or `LLDB_INVALID_REGNUM`.

# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_ppc64.cpp

## Purpose
This file implements register-info selection for POSIX big-endian PowerPC and PowerPC64. It chooses between 32-bit and 64-bit static register tables and records the matching GPR block size.

## Important APIs/data structures
Including `RegisterInfos_ppc64.h` under `DECLARE_REGISTER_INFOS_PPC64_STRUCT` provides `g_register_infos_ppc`, `g_register_infos_ppc64`, `GPR_PPC`, and `GPR_PPC64`. Helper functions return the appropriate table pointer and count for `llvm::Triple::ppc` or `llvm::Triple::ppc64`.

## Control flow
Construction calls the helpers, then switches on the machine to set `m_gpr_size`. Unsupported machines assert. The public getters return cached metadata.

## Dependencies
It includes `RegisterInfoPOSIX_ppc64.h`, LLDB defines, LLVM compiler helpers, and `RegisterInfos_ppc64.h`.

## Integration points
This class bridges PowerPC target architecture selection to LLDB register metadata. It is used by process plugins that need to expose registers without duplicating table-selection logic.

## Risks
The file name and class emphasize ppc64 but the implementation also supports 32-bit `ppc`; callers must not assume 64-bit GPRs. Assertions are the only guard against unsupported machines.

## Test/build signals
Build validates the generated table symbols. Runtime tests should confirm ppc and ppc64 table selection, GPR size, and register count differences.

# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_arm64.h

## Purpose
This header emits the base little-endian AArch64 `RegisterInfo` table. It defines LLDB register numbers, alias/invalidation metadata, and macros that are also reused by the SVE table header.

## Important APIs/data structures
The header requires offset macros for GPR, FPU, exception, debug, and debug-register definitions. It defines register-number enums for x/w GPRs, v/s/d FPU registers, FPSR/FPCR, exception registers, and debug registers. It declares containment arrays for parent x/v registers and invalidation arrays for w, s, and d pseudo registers. Macros such as `DEFINE_GPR64`, `DEFINE_GPR32`, `DEFINE_VREG`, `DEFINE_FPU_PSEUDO`, `DEFINE_EXTENSION_REG`, and `KIND_ALL_INVALID` build `RegisterInfo` entries. `g_register_infos_arm64_le` is the emitted base table.

## Control flow
All behavior is compile-time macro expansion under `DECLARE_REGISTER_INFOS_ARM64_STRUCT`. At runtime the table drives register name lookup, offset lookup, generic register roles, DWARF/EHFrame mapping, and cache invalidation for aliases.

## Dependencies
It includes LLDB define/enumeration/private headers plus `Utility/ARM64_DWARF_Registers.h` and `Utility/ARM64_ehframe_Registers.h`. It relies on the including `.cpp` to provide correct offset macros.

## Integration points
`RegisterInfoPOSIX_arm64.cpp` includes this header before the SVE header and uses its macros for extension and SVE definitions. Native contexts consume `g_register_infos_arm64_le` for base AArch64 targets without SVE.

## Risks
The table assumes little-endian pseudo-register offsets of zero. Any big-endian use would need different offsets. Alias invalidation for x/w and v/s/d registers must be correct to keep register caches coherent. The extension-register macros assign byte offset zero initially and depend on dynamic append logic to fix offsets.

## Test/build signals
Build-time macro checks catch missing offset definitions. Runtime tests should verify generic roles for x0-x7, fp/lr/sp/pc/cpsr; alias invalidation for w and s/d pseudo registers; and correct FPSR/FPCR offsets.

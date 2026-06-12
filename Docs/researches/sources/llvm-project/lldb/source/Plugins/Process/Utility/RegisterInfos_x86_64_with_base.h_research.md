# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_x86_64_with_base.h

## Purpose
This header defines an x86_64 register table variant that includes `fs_base` and `gs_base`. It serves platforms where segment-base registers are directly available and should be exposed as first-class LLDB registers.

## Important APIs/data structures
The primary data is `static RegisterInfo g_register_infos_x86_64_with_base[]`. It mirrors the standard x86_64 table but uses LLDB enum values from the `x86_64_with_base` namespace and containment/invalidation arrays from `RegisterInfos_x86_64_with_base_shared`. GPR entries include `fs_base` mapped to generic thread pointer and `gs_base`.

## Control flow
The file is compile-time macro expansion under `DECLARE_REGISTER_INFOS_X86_64_STRUCT`. It emits GPRs, aliases, FPRs, ST/MM, XMM, YMM, MPX, and debug registers, then verifies the count against `x86_64_with_base::k_num_registers`.

## Dependencies
It depends on the same storage-layout assumptions as `RegisterInfos_x86_64.h` plus `RegisterInfos_x86_64_with_base_shared.h`. It requires `GPR`, `UserArea`, `FPR`, `FXSAVE`, `XSAVE`, debug-register offset support, DWARF constants, and LLDB encoding/format definitions.

## Integration points
Native register contexts select this table when the process ABI or OS backend reports base registers. The shared helper arrays allow generic register-cache logic to invalidate aliases across 64-bit and subregister names. `fs_base` integrates with LLDB's generic thread pointer query.

## Risks
Because this table inserts `fs_base` and `gs_base` before `ds`/`es`, every enum boundary and register-count constant must stay synchronized with `lldb-x86-register-enums.h` and `GetRegInfoShared`. Consumers that assume the standard x86_64 order cannot reuse this table accidentally.

## Test/build signals
The local `static_assert` catches count drift. Runtime tests should compare register numbering against `GetRegInfoShared(..., true)`, verify `fs_base`/`gs_base` reads, alias invalidation, and remote/native register packet ordering.

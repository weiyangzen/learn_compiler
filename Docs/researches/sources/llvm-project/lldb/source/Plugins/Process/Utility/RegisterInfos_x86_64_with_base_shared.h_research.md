# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_x86_64_with_base_shared.h

## Purpose
This header declares shared helper metadata for x86 register tables, especially the x86_64 variant that includes `fs_base` and `gs_base`. It exposes register alias containment/invalidation arrays and a compact `RegInfo` summary API.

## Important APIs/data structures
`RegisterInfos_x86_64_with_base_shared` is a struct containing only static `uint32_t[]` declarations for contained and invalidated register lists. `RegInfo` stores counts and range endpoints for GPR, FPR, AVX, ST, MM, XMM, YMM, debug registers, and flags. `GetRegInfoShared(llvm::Triple::ArchType arch_type, bool with_base)` returns the summary for x86, x86_64, or x86_64-with-base.

## Control flow
The header itself has no runtime behavior. It defines the contract implemented by the `.cpp` file and consumed by macro-generated `RegisterInfo` tables.

## Dependencies
It includes `Plugins/Process/Utility/lldb-x86-register-enums.h`, `<stdint.h>`, and `Plugins/Process/Utility/NativeRegisterContextRegisterInfo.h`. The function signature depends on LLVM triple architecture types made visible through the included LLDB utility header chain.

## Integration points
`RegisterInfos_x86_64_with_base.h` references the static arrays when defining subregister and FPR alias relationships. Native register contexts call `GetRegInfoShared` to build register sets without duplicating enum arithmetic.

## Risks
The header exposes mutable raw arrays and a mutable `RegInfo &`, so accidental writes can corrupt global register metadata. Any enum reordering in `lldb-x86-register-enums.h` requires coordinated updates to the implementation arrays and range fields.

## Test/build signals
Compilation validates declarations against definitions in the `.cpp`. Functional tests should exercise alias cache invalidation and verify that `GetRegInfoShared` returns range endpoints matching both standard and with-base x86_64 tables.

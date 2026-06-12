# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_ppc64le.h

## Purpose
This header declares the PowerPC64 Linux native register-context class for LLDB. It documents that the implementation follows the OpenPOWER 64-bit ELFv2 ABI.

## Important APIs/data structures
`NativeRegisterContextLinux_ppc64le` derives directly from `NativeRegisterContextLinux`. It exposes register-set enumeration, individual/all-register access, VMX/VSX helpers, and a hardware watchpoint API. Private state stores `GPR`, `FPR`, `VMX`, `VSX`, and an array of sixteen `DREG` watchpoint/debug-register descriptors.

## Control flow
The class interface separates generic register APIs from vector-specific helpers and watchpoint management. Watchpoint methods track address, hit address, real requested address, control bits, reference count, kernel slot, and mode in `DREG` before synchronizing with ptrace in the implementation.

## Dependencies
It depends on `NativeRegisterContextLinux`, `lldb-ppc64le-register-enums.h`, and `RegisterInfos_ppc64le.h` with `DECLARE_REGISTER_INFOS_PPC64LE_STRUCT` enabled to materialize register storage structs.

## Integration points
`NativeThreadLinux` uses this class for hardware watchpoint operations on ppc64le. Register descriptions are shared with the Process Utility layer, and kernel watchpoint slot counts are cached in members declared here.

## Risks
The maximum hardware debug slot counts default to sixteen until queried. If callers use watchpoint methods before successful hardware-info refresh, behavior depends on implementation safeguards. Struct definitions imported from `RegisterInfos_ppc64le.h` must remain ABI-compatible with ptrace buffer expectations.

## Test/build signals
Compile coverage requires `__powerpc64__`. Runtime tests should validate VMX/VSX read/write and all hardware watchpoint methods, especially slot clearing and hit-address queries.

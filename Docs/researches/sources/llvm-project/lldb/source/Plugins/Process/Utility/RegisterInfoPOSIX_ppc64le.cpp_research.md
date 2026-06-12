# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_ppc64le.cpp

## Purpose
This file implements the little-endian PowerPC64 POSIX register-info provider. It selects the ppc64le static table and exposes its size and GPR layout.

## Important APIs/data structures
Including `RegisterInfos_ppc64le.h` emits `g_register_infos_ppc64le` and the `GPR` layout. Helper functions return the table pointer and count for `llvm::Triple::ppc64le`.

## Control flow
The constructor initializes cached table metadata through the helpers. Unsupported machine types assert. `GetGPRSize()`, `GetRegisterInfo()`, and `GetRegisterCount()` return simple cached/static values.

## Dependencies
It includes `RegisterInfoPOSIX_ppc64le.h`, LLDB defines, LLVM compiler helpers, and `RegisterInfos_ppc64le.h`.

## Integration points
The class is consumed by POSIX ppc64le native and process utility code for register enumeration and register buffer sizing.

## Risks
Architecture gating is assertion-based. Any mismatch between the `GPR` struct from the table header and native kernel register buffers would make `GetGPRSize()` wrong.

## Test/build signals
Build should validate generated ppc64le table symbols. Runtime tests should confirm register count, GPR size, and rejection/assertion behavior for non-ppc64le targets in debug builds.

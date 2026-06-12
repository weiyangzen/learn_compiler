# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextLinux_s390x.cpp

## Purpose
Provides Linux s390x register metadata through `RegisterInfoInterface`.

## Important APIs/data structures
Instantiates `g_register_infos_s390x` through `RegisterInfos_s390x.h`, selects it for `llvm::Triple::systemz`, and stores register count plus user-register count including Linux-specific registers.

## Control flow
Construction chooses the static table and counts using helper functions. `GetGPRSize` returns zero because this metadata provider does not define a contiguous GPR block size locally.

## Dependencies
Depends on the paired header, `RegisterContextPOSIX_s390x.h`, and the s390x register-info include fragment.

## Integration points
Used by Linux s390x process contexts to feed the POSIX s390x register context with platform-specific metadata.

## Risks
Only `systemz` is supported; other machines assert. Returning zero for GPR size is intentional here but can surprise code that expects every `RegisterInfoInterface` to expose a native GPR struct size.

## Test/build signals
Build signals include successful s390x metadata expansion. Runtime signals include correct Linux s390x register count, user register count, and register naming.

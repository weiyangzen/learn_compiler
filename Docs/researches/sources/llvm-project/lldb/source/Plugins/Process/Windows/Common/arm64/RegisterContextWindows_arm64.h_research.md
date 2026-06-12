# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/arm64/RegisterContextWindows_arm64.h

## Purpose
Declares the ARM64-specific Windows register context class.

## Important APIs and Data Structures
`RegisterContextWindows_arm64` derives from `RegisterContextWindows` and overrides register count, register info lookup, register set count/access, and single-register read/write.

## Control flow
The class is available only for ARM64 Windows builds. Runtime register-context creation is performed by `TargetThreadWindows`, which instantiates this class for frame zero.

## Dependencies
It depends on `RegisterContextWindows` and LLDB forward declarations, with preprocessor gating for `__aarch64__` or `_M_ARM64`.

## Integration points
It plugs into `TargetThreadWindows::CreateRegisterContextForFrame` and uses base caching/apply behavior for native Windows `CONTEXT` access.

## Risks
Cross-debugging is unavailable when the class is compiled out. Header declarations must remain aligned with architecture-specific register metadata in the implementation.

## Test/Build Signals
ARM64 Windows compile coverage and register API tests should validate the declared overrides.

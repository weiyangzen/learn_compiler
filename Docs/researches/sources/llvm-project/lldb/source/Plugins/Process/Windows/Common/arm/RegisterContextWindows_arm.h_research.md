# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/arm/RegisterContextWindows_arm.h

## Purpose
Declares the ARM-specific Windows register context class.

## Important APIs and Data Structures
`RegisterContextWindows_arm` derives from `RegisterContextWindows` and overrides register count, register-info lookup, register-set lookup, `ReadRegister`, and `WriteRegister`.

## Control flow
The header is compiled only for ARM Windows builds. The implementation relies on the base class for native context caching and applies ARM-specific register mapping in read/write overrides.

## Dependencies
It depends on the shared Windows register context base and LLDB forward declarations, guarded by `__arm__` or `_M_ARM`.

## Integration points
`TargetThreadWindows` includes and instantiates this class for ARM targets when the host build supports it.

## Risks
Preprocessor gating means this class is unavailable for cross-architecture debugging. Any change in base-class register API or Windows ARM `CONTEXT` fields must be reflected in the `.cpp`.

## Test/Build Signals
ARM Windows compile coverage is the primary build signal. Register read/write tests should ensure all declared overrides are reachable through `Thread::GetRegisterContext`.

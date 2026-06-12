# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/x64/RegisterContextWindows_x64.h

## Purpose
Declares the x86-64 Windows register context class.

## Important APIs and Data Structures
`RegisterContextWindows_x64` derives from `RegisterContextWindows` and overrides the register metadata and single-register read/write methods required by LLDB's `RegisterContext`.

## Control flow
The class is compiled only on x64 builds. `TargetThreadWindows` constructs it for frame-zero register access on x86-64 Windows targets.

## Dependencies
It depends on the shared Windows register context base and LLDB forward declarations, guarded by `__x86_64__` or `_M_X64`.

## Integration points
It integrates with process stop handling, stepping, watchpoints, and LLDB stack/unwind code through the common `RegisterContext` interface.

## Risks
Because it is compiled out on non-x64 hosts, foreign x64 target debugging is unsupported through this path. The declaration is minimal, so all architecture behavior is concentrated in the implementation.

## Test/Build Signals
x64 Windows compile coverage and register-context creation tests should validate this class.

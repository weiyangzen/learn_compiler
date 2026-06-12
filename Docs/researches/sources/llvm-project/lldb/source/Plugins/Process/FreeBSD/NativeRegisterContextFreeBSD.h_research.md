# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeRegisterContextFreeBSD.h

## Purpose
Declares the common base for FreeBSD native register contexts.

## Important APIs/data structures
`NativeRegisterContextFreeBSD`, `CreateHostNativeRegisterContextFreeBSD`, pure virtual `CopyHardwareWatchpointsFrom`, protected `GetProcess`, and `GetProcessPid`.

## Control flow
Architecture-specific implementations provide the factory symbol and implement register/watchpoint behavior while the base supplies process access helpers.

## Dependencies
Depends on `NativeRegisterContextRegisterInfo`, `NativeProcessFreeBSD`, and `NativeThreadFreeBSD` declarations.

## Integration points
This is the shared contract used by FreeBSD ARM, ARM64, PowerPC, and x86 register contexts.

## Risks
Only one architecture factory implementation should be compiled into a given final executable, as the comment notes. Watchpoint copying is mandatory even where hardware support is absent.

## Test/build signals
Successful architecture-specific factory linking and register-context creation are the main signals.

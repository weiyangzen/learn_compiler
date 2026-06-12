# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextFreeBSD_x86_64.h

## Purpose
Declares the FreeBSD x86_64 register metadata provider.

## Important APIs/data structures
The class derives from `RegisterInfoInterface`, overrides GPR size, register info, and register count, and stores a selected metadata pointer plus count.

## Control flow
Construction in the implementation chooses native x86_64 or adjusted i386 metadata based on `ArchSpec`.

## Dependencies
Depends on `RegisterInfoInterface.h`.

## Integration points
Used by POSIX x86 register contexts and FreeBSD process plugins to obtain platform-specific register tables.

## Risks
The stored pointer must refer to storage with static or otherwise stable lifetime. Unsupported architectures assert in the implementation.

## Test/build signals
Build signals are override compatibility; runtime signals are correct metadata selection for FreeBSD x86 and x86_64 targets.

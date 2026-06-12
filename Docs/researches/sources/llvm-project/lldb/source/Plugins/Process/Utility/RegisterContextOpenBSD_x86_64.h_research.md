# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextOpenBSD_x86_64.h

## Purpose
Declares the OpenBSD x86_64 register metadata provider.

## Important APIs/data structures
The class derives from `RegisterInfoInterface`, overrides GPR size, register info, and register count, and stores selected table pointer plus count.

## Control flow
Implementation selects x86_64 metadata at construction and exposes immutable values through overrides.

## Dependencies
Depends on `RegisterInfoInterface.h`.

## Integration points
Used by OpenBSD x86_64 process support.

## Risks
Only x86_64 is supported. The stored metadata pointer must have static lifetime.

## Test/build signals
Build signals are override compatibility and successful inclusion by OpenBSD amd64 process code.

# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextOpenBSD_i386.h

## Purpose
Declares the OpenBSD i386 register metadata provider.

## Important APIs/data structures
The class derives from `RegisterInfoInterface` and overrides GPR size, register info, and register count.

## Control flow
Implementation returns the OpenBSD i386 static register table for x86 targets.

## Dependencies
Depends on `RegisterInfoInterface.h`.

## Integration points
Used by OpenBSD i386 process support.

## Risks
Metadata-only scope means live register transfer is handled elsewhere. Unsupported architectures assert in the implementation.

## Test/build signals
Build signals are override compatibility and successful OpenBSD i386 process integration.

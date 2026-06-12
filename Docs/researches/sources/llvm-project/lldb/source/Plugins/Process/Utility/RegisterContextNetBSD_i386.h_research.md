# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextNetBSD_i386.h

## Purpose
Declares the NetBSD i386 register metadata provider.

## Important APIs/data structures
The class derives from `RegisterInfoInterface` and overrides GPR size, register info, and register count.

## Control flow
Implementation returns the NetBSD i386 register table for x86-compatible architectures.

## Dependencies
Depends on `RegisterInfoInterface.h`.

## Integration points
Used by NetBSD x86 process contexts and compatibility metadata paths.

## Risks
The header is metadata-only; live register access is supplied by higher-level process register contexts.

## Test/build signals
Build signals are override compatibility and successful inclusion by NetBSD x86 support.

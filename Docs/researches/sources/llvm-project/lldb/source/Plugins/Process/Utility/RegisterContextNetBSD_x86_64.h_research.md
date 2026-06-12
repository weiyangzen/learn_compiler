# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextNetBSD_x86_64.h

## Purpose
Declares the NetBSD x86_64 register metadata provider.

## Important APIs/data structures
The class derives from `RegisterInfoInterface`, overrides GPR size, register info, total count, and user-register count, and stores selected table metadata.

## Control flow
Implementation selects native or compatibility metadata from the target architecture.

## Dependencies
Depends on `RegisterInfoInterface.h`.

## Integration points
Used by NetBSD x86 process register contexts.

## Risks
The selected metadata pointer must remain stable for the object lifetime, and unsupported machines assert in implementation helpers.

## Test/build signals
Build signals are override compatibility and construction by NetBSD process support.

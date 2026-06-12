# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextLinux_x86_64.h

## Purpose
Declares the Linux x86_64 metadata provider that extends `RegisterContextLinux_x86`.

## Important APIs/data structures
The class exposes constructor, static and virtual GPR-size methods, register-info lookup, total count, and user-register count. It stores a selected table pointer and counts.

## Control flow
Implementation chooses either native x86_64 metadata or adjusted i386 metadata based on `ArchSpec`.

## Dependencies
Depends on `Plugins/Process/Utility/RegisterContextLinux_x86.h`.

## Integration points
Used by Linux x86 process contexts to obtain ABI-correct register metadata.

## Risks
The selected pointer must remain valid for the object lifetime; unsupported architectures assert in helper code.

## Test/build signals
Build signals are override compatibility and successful inclusion by Linux x86_64 process code.

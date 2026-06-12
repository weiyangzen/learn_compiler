# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextLinux_i386.h

## Purpose
Declares the Linux i386 register metadata provider built on `RegisterContextLinux_x86`.

## Important APIs/data structures
The class exposes the constructor, static and virtual GPR-size methods, register-info lookup, total count, and user-register count.

## Control flow
Implementation supplies Linux-specific `orig_eax` metadata to the base and returns the static i386 register table.

## Dependencies
Depends on `Plugins/Process/Utility/RegisterContextLinux_x86.h`.

## Integration points
Used by Linux x86 process plugins and the Linux x86_64 compatibility path.

## Risks
Unsupported architecture handling lives in the implementation; callers must pass x86-compatible `ArchSpec` values.

## Test/build signals
Build signals are override compatibility and successful inclusion from Linux x86 register context code.

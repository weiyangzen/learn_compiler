# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextLinux_s390x.h

## Purpose
Declares the Linux s390x `RegisterInfoInterface` implementation.

## Important APIs/data structures
The class overrides GPR size, register info, total register count, and user register count, and stores the selected table pointer and counts.

## Control flow
The implementation initializes immutable metadata from the target architecture and exposes it through the virtual interface.

## Dependencies
Depends on `RegisterInfoInterface.h`.

## Integration points
Consumed by Linux s390x POSIX register contexts.

## Risks
The class is metadata-only and does not perform live register reads or writes. Unsupported architectures assert in helper selection.

## Test/build signals
Build signals are override compatibility and successful construction by Linux s390x process code.

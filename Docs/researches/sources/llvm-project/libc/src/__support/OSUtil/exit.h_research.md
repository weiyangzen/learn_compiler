# Research: sources/llvm-project/libc/src/__support/OSUtil/exit.h

## Purpose
Declares the platform-specific internal exit hook.

## Important APIs/Data Structures
The only API is `[[noreturn]] void internal::exit(int status)`.

## Control Flow
No implementation is present in the header.

## Dependencies
It depends on config macros.

## Integration Points
OS-specific `exit.cpp` files define this function, and libc code can include the common declaration.

## Risks
The noreturn contract depends on each platform implementation. Missing platform object linkage causes unresolved symbols.

## Test/Build Signals
Build tests should ensure exactly one platform implementation is linked for each target OS.

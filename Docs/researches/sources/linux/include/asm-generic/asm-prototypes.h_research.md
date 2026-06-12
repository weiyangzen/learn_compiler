# Research: sources/linux/include/asm-generic/asm-prototypes.h

## Purpose
Declares common C prototypes for low-level memory routines that may be implemented or referenced by assembly code.

## Important APIs/Data Structures
Declares `__memset`, `__memcpy`, `__memmove`, and public `memset`, `memcpy`, `memmove` prototypes using `__kernel_size_t`. Includes `linux/bitops.h` first.

## Control Flow
No runtime logic is defined. The declarations ensure consistent symbol prototypes across C and assembly-linked implementations.

## Dependencies
Depends on `linux/bitops.h` and the typedef `__kernel_size_t` from kernel type headers.

## Integration Points
Used by architecture builds and modversion/prototype generation for assembly-callable helper symbols.

## Risks
Prototype mismatches can create ABI or calling-convention bugs in assembly implementations. The generic declarations must match actual memory routine definitions.

## Test/Build Signals
Build and modpost warnings are the primary signals. Link success for assembly objects referencing these symbols validates the declarations.

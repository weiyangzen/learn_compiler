# Research: sources/linux/arch/xtensa/include/uapi/asm/swab.h

## Purpose
- Provides Xtensa-optimized byte-swap helpers for 16-bit and 32-bit userspace-visible code paths.

## Important APIs/Data Structures
- `__SWAB_64_THRU_32__`, `__arch_swab32()`, and `__arch_swab16()`.

## Control Flow
- The 32-bit and 16-bit helpers use Xtensa ISA shift/select instructions and comments document a compiler quirk that requires explicit masking behavior for 16-bit returns.

## Dependencies
- Depends on `linux/types.h` and compiler attribute macros.

## Integration Points
- Used by generic byte-order code that wants architecture-specific swap implementations.

## Risks
- The header explicitly encodes cross-compiler behavior assumptions; refactoring the temporary types or inline assembly can reintroduce wrong upper-half garbage on some toolchains.

## Test/Build Signals
- Build signal is successful compilation across Xtensa compilers.
- Runtime signal is correct endian conversion of protocol and filesystem fields.

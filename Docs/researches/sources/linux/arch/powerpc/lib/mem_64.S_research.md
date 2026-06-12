# Research: sources/linux/arch/powerpc/lib/mem_64.S

## Purpose
This file implements 64-bit PowerPC `memset` and `memmove` support, plus internal fixed-width memset helpers used by the architecture library.

## Important APIs/Data Structures
Exported interfaces are `__memset16`, `__memset32`, `__memset64`, `memset`, `memmove`, and `backwards_memcpy`, with KASAN-aware symbol wrappers on the public entry points. The key control structure is the progressive alignment and block-size decomposition encoded through CR fields.

## Control Flow
`__memset16`, `__memset32`, and `__memset64` build the repeated fill pattern and fall into the common `memset` body. `memset` aligns the destination to 8 bytes, emits large 64-byte unrolled stores, then 32/16/8-byte sub-blocks, and finally byte/halfword/word tails. `memmove` checks for overlap and either branches into `backwards_memcpy` or falls through to `memcpy` in another file. `backwards_memcpy` copies from the end using word pairs when possible, then handles smaller tails.

## Dependencies
It depends on PowerPC64 store instructions, ABI condition-register manipulation macros, and KASAN wrapper definitions.

## Integration Points
The makefile includes this file in `obj64-y`; it supplies the standard memory primitives for 64-bit builds, except for forward `memcpy`, which lives in `memcpy_64.S`.

## Risks
The routines are heavily optimized around alignment and overlap assumptions. Because `memmove` forwards to external `memcpy` when safe, the split across files is part of the correctness contract.

## Test/Build Signals
The object is always part of the PPC64 library set. Public symbols are exported, and KASAN exports indicate that sanitized builds still expect these exact architecture entry points.

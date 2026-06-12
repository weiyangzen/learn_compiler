# Research: sources/linux/arch/mips/lib/bswapsi.c

## Purpose
- Implements the libgcc-style 32-bit byte-swap intrinsic `__bswapsi2` for compiler-generated kernel code.

## Important APIs/Data Structures
- `__bswapsi2(unsigned int u)` returns `___constant_swab32(u)` and is exported.

## Control Flow
- This is a direct wrapper around the constant 32-bit swab helper.

## Dependencies
- Depends on `uapi/linux/swab.h`, compiler attributes, and symbol export support.

## Integration Points
- Satisfies compiler-emitted references to `__bswapsi2` in MIPS kernel builds.

## Risks
- The code is simple; the meaningful risk is only missing linkage coverage for compiler-generated calls.

## Test/Build Signals
- Successful linking of users of `__bswapsi2` is the build signal.

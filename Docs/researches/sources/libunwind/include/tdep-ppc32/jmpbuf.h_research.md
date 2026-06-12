# Research: sources/libunwind/include/tdep-ppc32/jmpbuf.h

## Purpose
Defines PPC32 `jmp_buf` indexes used by libunwind when reconstructing execution state from saved jump buffers.

## Important APIs/Data Structures
- `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, `JB_MASK`.

## Control Flow
No executable logic is present.

## Dependencies
- Assumes a glibc/NPTL-compatible jump-buffer layout.

## Integration Points
- Selected by the generic `include/tdep/jmpbuf.h` dispatcher for 32-bit PowerPC.

## Risks
- The header is copy-derived from PPC64-era work, so libc layout assumptions should be validated against real PPC32 targets.

## Test/Build Signals
- Build signal: PPC32 jump-buffer support compiles.
- Runtime signal: SP, return address, and signal-mask recovery from `jmp_buf` is correct.

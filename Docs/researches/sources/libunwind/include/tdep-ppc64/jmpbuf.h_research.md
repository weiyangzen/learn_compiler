# Research: sources/libunwind/include/tdep-ppc64/jmpbuf.h

## Purpose
Defines PPC64 `jmp_buf` indexes for recovering stack pointer, return address, and signal-mask state.

## Important APIs/Data Structures
- `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, and `JB_MASK`.

## Control Flow
No runtime behavior; the file exists to supply constants.

## Dependencies
- Assumes a compatible glibc/NPTL `jmp_buf` layout on PPC64.

## Integration Points
- Included through `include/tdep/jmpbuf.h` on PPC64 targets.

## Risks
- Layout mismatches across libcs or ABIs would directly break saved-state reconstruction.

## Test/Build Signals
- Build signal: PPC64 jump-buffer support compiles.
- Runtime signal: SP/RP/mask extraction from real `jmp_buf` instances matches expectations.

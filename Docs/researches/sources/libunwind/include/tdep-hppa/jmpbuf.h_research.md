# Research: sources/libunwind/include/tdep-hppa/jmpbuf.h

## Purpose
Defines HPPA `jmp_buf` slot indexes needed by libunwind.

## Important APIs/Data Structures
- `JB_SP` is conditionally defined only if not already provided.
- `JB_RP`, `JB_MASK_SAVED`, and `JB_MASK` define return pointer and signal-mask slots.

## Control Flow
No runtime behavior. The only compile-time branch is the `#ifndef JB_SP` guard that permits an externally supplied stack-slot index.

## Dependencies
- Assumes glibc/NPTL-style jump-buffer semantics.

## Integration Points
- Pulled in via `include/tdep/jmpbuf.h` for HPPA targets.

## Risks
- Partial overridability of `JB_SP` means consumers can see different layouts depending on prior includes.
- Any libc layout drift breaks unwind reconstruction around `jmp_buf`.

## Test/Build Signals
- Build signal: HPPA sources compile regardless of whether `JB_SP` was predefined.
- Runtime signal: SP/RP extraction from saved jump buffers is accurate.

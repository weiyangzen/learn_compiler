# Research: sources/libunwind/include/x86/jmpbuf.h

## Purpose
Provides a legacy x86-specific `jmp_buf` index header outside the `tdep-x86` tree, exposing the Linux/glibc layout used by some consumers.

## Important APIs/Data Structures
- `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, and `JB_MASK`.
- The values match the Linux x86 layout also used in the x86 target-dependent header.

## Control Flow
No runtime behavior.

## Dependencies
- Assumes the glibc/NPTL x86 `jmp_buf` layout.

## Integration Points
- May serve older include paths or consumers expecting `include/x86/jmpbuf.h` directly rather than the newer `tdep` dispatcher.

## Risks
- Duplicated definitions across `include/x86/jmpbuf.h` and `include/tdep-x86/jmpbuf.h` can drift over time.
- The file does not branch for FreeBSD the way the newer x86 target-dependent header does.

## Test/Build Signals
- Build signal: direct includes of the legacy header still compile.
- Maintenance signal: values should stay synchronized with the Linux branch of `tdep-x86/jmpbuf.h`.

# Research: sources/libunwind/include/tdep-arm/jmpbuf.h

## Purpose
Defines ARM jump-buffer slot indexes used when libunwind reconstructs state from `jmp_buf`.

## Important APIs/Data Structures
- Macros: `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, `JB_MASK`.
- Comments state the intent is to match glibc's jump-buffer indexes.

## Control Flow
No executable logic. Consumers index opaque `jmp_buf` storage using these constants.

## Dependencies
- Assumes an ARM glibc/NPTL-compatible `jmp_buf` layout.

## Integration Points
- Selected through `include/tdep/jmpbuf.h` for ARM builds.
- Used by jump-buffer-aware unwind or thread-library integration code.

## Risks
- Marked `FIXME for ARM!`, indicating the offsets may not be fully validated.
- Incorrect offsets would corrupt SP, return address, or signal-mask recovery.

## Test/Build Signals
- Build signal: ARM code using `JB_*` compiles.
- Runtime signal: setjmp/longjmp-related unwinding restores the expected ARM stack and return state.

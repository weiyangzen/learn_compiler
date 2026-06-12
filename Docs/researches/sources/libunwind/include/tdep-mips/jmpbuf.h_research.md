# Research: sources/libunwind/include/tdep-mips/jmpbuf.h

## Purpose
Defines provisional MIPS `jmp_buf` indexes for libunwind.

## Important APIs/Data Structures
- `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, `JB_MASK`.
- Comment explicitly says `FIXME for MIPS!`, indicating these offsets are not fully validated.

## Control Flow
No runtime logic; the constants guide `jmp_buf` indexing.

## Dependencies
- Assumes a glibc-like jump-buffer layout.

## Integration Points
- Selected by `include/tdep/jmpbuf.h` for MIPS builds.

## Risks
- The `FIXME` means unwind behavior around `setjmp`/`longjmp` is a probable correctness hotspot.

## Test/Build Signals
- Build signal: MIPS jump-buffer consumers compile.
- Runtime signal: setjmp-based recovery should be explicitly validated because the layout is marked tentative.

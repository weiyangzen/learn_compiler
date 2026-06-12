# Research: sources/libunwind/include/tdep-tilegx/jmpbuf.h

## Purpose
Defines provisional TileGX `jmp_buf` slot indexes for libunwind.

## Important APIs/Data Structures
- `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, and `JB_MASK`.
- The comment `FIXME for Tilegx!` indicates the layout is provisional.

## Control Flow
No runtime behavior.

## Dependencies
- Assumes a glibc-like jump-buffer layout.

## Integration Points
- Selected via `include/tdep/jmpbuf.h` on TileGX.

## Risks
- The explicit `FIXME` makes this a likely correctness gap for setjmp-based unwinding.

## Test/Build Signals
- Build signal: TileGX jump-buffer-aware sources compile.
- Runtime signal: setjmp/longjmp-related unwind recovery requires explicit validation because offsets are not fully trusted.

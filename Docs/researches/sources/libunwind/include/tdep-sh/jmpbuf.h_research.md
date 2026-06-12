# Research: sources/libunwind/include/tdep-sh/jmpbuf.h

## Purpose
Defines SuperH `jmp_buf` indexes using an explicitly documented SH4 glibc slot layout.

## Important APIs/Data Structures
- Comments list the SH4 jump-buffer contents slot by slot.
- `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, and `JB_MASK` are derived from that layout.

## Control Flow
No runtime logic. The header encodes a documented data layout.

## Dependencies
- Assumes the SH4 glibc `jmp_buf` structure matches the comment.

## Integration Points
- Selected through `include/tdep/jmpbuf.h` on SH targets.

## Risks
- The mask slots extend beyond the explicitly listed content entries, so consumers depend on additional ABI knowledge not fully spelled out in the comment.

## Test/Build Signals
- Build signal: SH jump-buffer code compiles.
- Runtime signal: SP and return PC recovery from SH4 `jmp_buf` matches actual saved state.

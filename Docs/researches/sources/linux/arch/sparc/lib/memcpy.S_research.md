# Research: sources/linux/arch/sparc/lib/memcpy.S

## Purpose
Older generic SPARC memcpy/memmove implementation with separate forward-copy and overlap-aware reverse-copy logic.

## Important APIs/Data Structures
- Public entry points: `memcpy` and `memmove`.
- Important macro kernels: `MOVE_BIGCHUNK`, `MOVE_BIGALIGNCHUNK`, `MOVE_LASTCHUNK`, and `MOVE_LASTALIGNCHUNK`.

## Control Flow
The `memmove` entry first checks for overlap and uses a reverse byte loop when necessary. The main `memcpy` path then dispatches by relative alignment and length, aligns the source, uses unrolled 128-byte chunk loops with either scalar or `std` stores, and finishes with table-driven tails for the remaining bytes.

## Dependencies
This file is largely self-contained apart from `linux/export.h`. Build-visible context: `lib-$(CONFIG_SPARC32) += memcpy.o memset.o`; `lib-$(CONFIG_SPARC64) += U1memcpy.o U1copy_from_user.o U1copy_to_user.o`; `lib-$(CONFIG_SPARC64) += U3memcpy.o U3copy_from_user.o U3copy_to_user.o`; `lib-$(CONFIG_SPARC64) += NGmemcpy.o NGcopy_from_user.o NGcopy_to_user.o`

## Integration Points
It is the classic generic memory-copy implementation for older SPARC code paths and serves as the baseline that newer CPU-family patchers may replace.

## Risks
It is hand-optimized assembly with many alignment branches. The biggest semantic risk is accidental overlap misuse by callers who should have used `memmove`.

## Test/Build Signals
The source is 463 lines long and exposes 2 locally visible symbol(s). Observable implementation traits in the file are register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.

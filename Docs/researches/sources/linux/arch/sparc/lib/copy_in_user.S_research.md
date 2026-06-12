# Research: sources/linux/arch/sparc/lib/copy_in_user.S

## Purpose
Raw user-to-user copy helper used for compat-layer moves and register-window copying, with deliberately simple alignment handling.

## Important APIs/Data Structures
- Public entry point: `raw_copy_in_user`.
- Important helper labels: `__retl_o4_plus_8`, `__retl_o2_plus_4`, and `__retl_o2_plus_1`, which encode progress returns for exception-table fixups.

## Control Flow
The function checks for zero length, handles medium aligned spans with 8-byte loads/stores, handles `len <= 16` with 4-byte transfers, and falls back to byte copies otherwise. Every load/store is wrapped in an exception-table macro so faults can return a partial-progress count instead of crashing.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`, `asm/asi.h`; the routine assumes `%asi` already selects user access. Build-visible context: `lib-$(CONFIG_SPARC64) += copy_in_user.o memmove.o`

## Integration Points
This is the raw helper used when both source and destination are user pointers, particularly in compat and thread-management paths where the transfers are usually small and aligned.

## Risks
Because it assumes user ASI state and keeps the algorithm intentionally simple, incorrect caller setup or return-value handling is the main failure mode.

## Test/Build Signals
The source is 110 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are fault fixups, ASI-aware memory access. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.

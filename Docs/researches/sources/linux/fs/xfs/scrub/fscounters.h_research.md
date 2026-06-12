# Research: sources/linux/fs/xfs/scrub/fscounters.h

## Purpose
`fscounters.h` defines the state block shared between filesystem counter scrub and repair.

## Important APIs/Data Structures
`struct xchk_fscounters` stores the scrub context, computed `icount`, `ifree`, `fdblocks`, `frextents`, delayed realtime extents, valid inode count bounds, and whether the filesystem is frozen.

## Control Flow
The structure is allocated by `xchk_setup_fscounters`, filled during `xchk_fscounters`, consumed by `xrep_fscounters`, and inspected by cleanup to determine whether thawing is necessary.

## Dependencies
It depends on XFS scrub context declarations, 64-bit counter types, and the higher-level counter scrub/repair code for lifecycle management.

## Integration Points
`fscounters.c` populates the structure from per-AG/per-rtgroup observations. `fscounters_repair.c` uses it as the authoritative replacement value source after a frozen scrub phase.

## Risks
The struct carries both observed values and freeze state; repair must not trust it unless `frozen` is true. Stale or incomplete values would cause incorrect counter resets, so scrub marks incomplete on aggregation failures.

## Test/Build Signals
Header build coverage comes from both scrub and repair compilation. Runtime validation should check that cleanup flips `frozen` false only after thaw and that repair rejects unfrozen state.

# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_hwdb.c

## Purpose
`etnaviv_hwdb.c` provides a small hardware database of known Vivante GC GPU identities. It overrides or fills hardware-reported identity/specification fields when the probed model/revision/product/customer/ECO tuple matches an entry.

## Important APIs/Data Structures
The main data structure is the static `etnaviv_chip_identities[]` table. Each entry is a full `struct etnaviv_chip_identity`, including feature words, minor feature words, shader/core dimensions, pixel pipes, NN core count, instruction/constant limits, and wildcard-capable ID fields using `~0U`. Public API: `etnaviv_fill_identity_from_hwdb()`.

## Control Flow
`etnaviv_fill_identity_from_hwdb()` saves the currently probed product/customer/ECO IDs, scans the table for matching model and revision, then accepts exact or wildcard product/customer/ECO matches. On a match it copies the whole table identity into `gpu->identity`, restores original ID values where the table used wildcards, and returns `true`; otherwise it returns `false`.

## Dependencies
It depends on `etnaviv_gpu.h` for `struct etnaviv_gpu` and identity definitions. It is called by hardware identification in `etnaviv_gpu.c` before fallback register-derived feature/spec extraction.

## Integration Points
The HWDB provides trusted feature/spec data for GPUs whose registers are incomplete, misleading, or risky to read. Later GPU parameter ioctls, MMU version selection, perfmon domain exposure, and clock/reset quirks consume the resulting identity.

## Risks
Incorrect table entries can enable unsupported features or mask available ones. Wildcards broaden matching and must be used carefully. New GPU revisions absent from the table fall back to register parsing, which may be less reliable.

## Test/Build Signals
Build coverage is simple C table initialization plus the exported function. Runtime signals include probe logs for matched GPUs, expected feature bits in debugfs/param queries, and absence of unsafe register reads for known problematic cores.

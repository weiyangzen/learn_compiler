# Research: sources/linux/arch/powerpc/sysdev/dcr.c

## Purpose
Supplies small helper routines for parsing DCR resource ranges from device tree and exports the shared spinlock used for indirect DCR accesses.

## Important APIs/Data Structures
Exports `dcr_resource_start()`, `dcr_resource_len()`, and `dcr_ind_lock`. The functions parse the `dcr-reg` property as pairs of start/length cells.

## Control Flow
Each helper fetches the `dcr-reg` property, validates size/alignment and requested index, then returns the corresponding start or length cell; otherwise it returns 0. `dcr_ind_lock` is defined once here for global serialization.

## Dependencies
Depends on OF property accessors and the DCR header interfaces.

## Integration Points
Used by DCR-using platform code to translate OF-described DCR windows into numeric register ranges, and by indirect DCR accessor code that needs a shared lock symbol.

## Risks
The validation is intentionally minimal and returns 0 on malformed input, so callers must treat zero carefully. Property layout assumptions are fixed to two-cell entries.

## Test/Build Signals
Build success is simple. Runtime validation comes from correct DCR window parsing on DT-described devices and stable indirect-access serialization via the exported lock.

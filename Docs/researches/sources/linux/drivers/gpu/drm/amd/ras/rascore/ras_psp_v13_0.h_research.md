# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_psp_v13_0.h

## Purpose
`ras_psp_v13_0.h` declares the PSP v13 RAS ops table used by the generic PSP layer.

## Important APIs/Data Structures
The only exported symbol is `ras_psp_v13_0`, a `const struct ras_psp_ip_func` containing ring write-pointer get/set callbacks.

## Control Flow
The header has no flow. `ras_psp.c` selects this table during PSP hardware init for supported PSP 13.x versions.

## Dependencies
It includes `ras_psp.h` for the generic callback structure.

## Integration Points
`ras_psp_v13_0.c` defines the table, and `ras_psp.c` references it in the version selector.

## Risks
The header does not encode which IP versions are supported; that policy lives in `ras_psp.c`. Keeping the selector and implementation aligned is required.

## Test/Build Signals
Build should catch missing definition or signature mismatch for `ras_psp_v13_0`. Version selector tests should verify every intended PSP v13 IP maps to this table.

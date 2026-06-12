# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_nbio_v7_9.h

## Purpose
`ras_nbio_v7_9.h` declares the NBIO 7.9 RAS ops table exported to the generic NBIO adapter.

## Important APIs/Data Structures
The sole exported symbol is `ras_nbio_v7_9`, a `const struct ras_nbio_ip_func` with interrupt and NPS-mode callbacks.

## Control Flow
The header has no flow. `ras_nbio.c` selects the exported ops table during hardware init for supported NBIO 7.9.x versions.

## Dependencies
It includes `ras_nbio.h` for the generic callback structure.

## Integration Points
`ras_nbio_v7_9.c` defines the table; `ras_nbio.c` references it in the version selector.

## Risks
Minimal header surface means all generation-specific register behavior is hidden in the `.c` file. Future callback additions require updating both generic and versioned declarations.

## Test/Build Signals
Build should catch missing definition or type mismatch for `ras_nbio_v7_9`. Version selector tests should verify both 7.9.0 and 7.9.1 map to this table.

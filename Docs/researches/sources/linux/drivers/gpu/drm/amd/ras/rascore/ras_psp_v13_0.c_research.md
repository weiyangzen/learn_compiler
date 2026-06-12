# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_psp_v13_0.c

## Purpose
`ras_psp_v13_0.c` provides PSP v13-specific ring write-pointer access for RAS PSP command submission.

## Important APIs/Data Structures
The exported ops table is `ras_psp_v13_0`. It implements `psp_ras_ring_wptr_get` and `psp_ras_ring_wptr_set` by reading/writing MP0 SMN register `regMP0_SMN_C2PMSG_67`.

## Control Flow
The get callback reads the SOC15 MP0 register and returns the write pointer. The set callback writes the new pointer value and returns 0. These callbacks are used by `ras_psp.c` when placing PSP ring frames.

## Dependencies
It depends on `ras.h`, `ras_psp_v13_0.h`, and SOC15 register read/write macros.

## Integration Points
`ras_psp.c` selects this ops table for supported PSP 13.x IP versions and calls it during `write_frame_to_ras_psp_ring()`.

## Risks
The register address is generation-specific. If PSP ring write pointer moves on a new IP stepping but the selector still maps to this table, command submission can corrupt or stall.

## Test/Build Signals
Tests should mock register reads/writes around ring slot calculation. Build should verify MP0 SOC15 access macros and register constants resolve.

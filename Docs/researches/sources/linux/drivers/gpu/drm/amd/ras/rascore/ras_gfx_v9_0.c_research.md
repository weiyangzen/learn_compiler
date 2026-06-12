# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_gfx_v9_0.c

## Purpose
`ras_gfx_v9_0.c` implements GFX v9 RAS subblock translation. It maps driver-facing `ras_gfx_v9_subblock` values to TA-facing subblock ids and validates whether a requested error type is supported by hardware and software.

## Important APIs/Data Structures
The exported object is `gfx_ras_func_v9_0`. Internally, `enum ta_gfx_v9_subblock` mirrors the TA subblock numbering, and `struct ras_gfx_subblock_t` stores name, TA id, hardware-supported error mask, and software-supported error mask. `ras_gfx_v9_0_subblocks[]` is the central table.

## Control Flow
`gfx_v9_0_get_ta_subblock()` validates that the subblock index is in range, that the table entry is populated, that hardware supports the requested error type, and that driver software supports it. On success it writes the TA subblock id.

## Dependencies
It depends on `ras.h`, `ras_gfx_v9_0.h`, and `ras_core_status.h`. It is selected by `ras_gfx.c`.

## Integration Points
RAS TA trigger flow in `ras_psp.c` uses this implementation for GFX block error injection on GFX 9.4.x and 9.5.0 configurations.

## Risks
The table must stay index-aligned with `enum ras_gfx_v9_subblock`; missing entries produce `-EPERM`. Error masks are dense bit values and easy to misconfigure. The local TA enum must stay synchronized with firmware TA expectations.

## Test/Build Signals
Tests should probe representative supported and unsupported subblocks/error masks, out-of-range indexes, and GFX 9.5.0 paths. Build should catch enum/table initializer drift only partially; runtime validation is still needed.

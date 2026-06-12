# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/oimm.c

## Purpose
`oimm.c` selects and initializes the overlay immediate channel class for pre-GV100 overlay windows.

## Important APIs/data structures
It implements `nv50_oimm_init`, which scans a small class table mapping display overlay immediate classes to `oimm507b_init`.

## Control flow
The function asks `nvif_mclass` which overlay immediate class is supported by the display object. If none match it logs an error and returns the class-selection error. Otherwise it calls the selected initializer for the passed `nv50_wndw`.

## Dependencies
It depends on `oimm.h`, `nvif/class.h`, `nv50_disp`, and the `oimm507b_init` implementation in this subset.

## Integration points
`ovly.c` calls `nv50_oimm_init` after constructing an overlay window so point/position updates can use the immediate-channel function path inherited from cursor immediate handling.

## Risks
The class table is generation-gated; missing a supported class blocks overlay creation. The file assumes all listed classes can use the same `oimm507b` implementation.

## Test/build signals
Signals include successful overlay creation on NV50 through GK104-era display classes and absence of `No supported overlay immediate class` errors.

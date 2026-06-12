# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/base.c

## Purpose
This file selects the correct NV50 primary base-channel implementation for a display head by querying supported display channel classes.

## Important APIs/Data Structures
- `nv50_base_new()` contains the class-to-constructor table for base channels.
- The table maps NV50/G82/GT200/GT214 classes to `base507c_new()` or `base827c_new()`, GF110 to `base907c_new()`, and GK104/GK110 to `base917c_new()`.

## Control Flow
`nv50_base_new()` calls `nvif_mclass()` on the display object with the candidate class table. If no class is supported it logs an error and returns the negative result. Otherwise it dispatches to the constructor associated with the selected class and passes the head id and object class.

## Dependencies
It depends on `base.h`, `nvif/class.h`, and `nv50_disp(drm->dev)` to access the display object used for class probing.

## Integration Points
Display initialization calls this per head to create the DRM primary plane/window for that head. The selected implementation plugs into the generic `nv50_wndw` plane infrastructure and later participates in atomic commits.

## Risks
The class ordering is the compatibility policy; incorrect ordering can select an older implementation on newer hardware or miss a supported class. A missing Kbuild object or constructor declaration would break linkage.

## Test/Build Signals
Build signals are symbol resolution for all listed constructors. Runtime signals include no `No supported base class` error and successful primary plane creation on each supported chipset family.

# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/curs.c

## Purpose
This file selects the correct NV50 cursor immediate-channel implementation for a display head by probing supported cursor object classes.

## Important APIs/Data Structures
- `nv50_curs_new()` contains the cursor class-to-constructor table.
- The table maps NV50/G82/GT214 to `curs507a_new()`, GF110/GK104 to `curs907a_new()`, and GV100/TU102/GA102/GB202 to `cursc37a_new()`.

## Control Flow
The function calls `nvif_mclass()` against the display object. If no class matches, it logs an error and returns the negative class-probe result. Otherwise it dispatches to the selected constructor with the head id and object class.

## Dependencies
It depends on `curs.h`, `nvif/class.h`, and `nv50_disp(drm->dev)`.

## Integration Points
Display initialization calls this per head to create the DRM cursor plane/window. The selected immediate-channel implementation later handles cursor position updates and image state integration with the head atom.

## Risks
Class ordering determines which cursor method encoding is selected. A missing constructor object in Kbuild or an unsupported class mapping causes cursor plane creation failure.

## Test/Build Signals
Signals include successful cursor plane creation on each supported class family and no `No supported cursor immediate class` error during display initialization.

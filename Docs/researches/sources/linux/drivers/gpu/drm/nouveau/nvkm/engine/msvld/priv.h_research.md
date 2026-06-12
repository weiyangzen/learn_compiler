# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/msvld/priv.h

## Purpose
Declares private MSVLD constructor and shared generation init helpers.

## Important APIs/Data Structures
The header declares `nvkm_msvld_new_()`, `g98_msvld_init()`, and `gf100_msvld_init()`.

## Control Flow
Generation files include this header, define a Falcon function table, and pass it to the shared constructor.

## Dependencies
Includes `<engine/msvld.h>`.

## Integration Points
Provides the local ABI for MSVLD base and generation wrappers.

## Risks
Prototype drift affects all MSVLD variants.

## Test/Build Signals
Compilation of all MSVLD files validates this header.

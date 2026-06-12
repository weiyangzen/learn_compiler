# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/priv.h

## Purpose
Declares private MSPDEC constructor and shared init helpers.

## Important APIs/Data Structures
The header declares `nvkm_mspdec_new_()`, `g98_mspdec_init()`, and `gf100_mspdec_init()`.

## Control Flow
Generation files include this header, define a `nvkm_falcon_func`, and pass it to `nvkm_mspdec_new_()`.

## Dependencies
Includes `<engine/mspdec.h>` and relies on Falcon types from broader NVKM headers.

## Integration Points
Acts as the local private ABI among MSPDEC base and generation files.

## Risks
Prototype changes can break all MSPDEC wrappers.

## Test/Build Signals
Compilation of all MSPDEC files validates the declarations.

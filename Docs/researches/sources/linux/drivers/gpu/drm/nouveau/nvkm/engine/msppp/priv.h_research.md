# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/msppp/priv.h

## Purpose
Declares private MSPPP constructor and shared G98 init helper.

## Important APIs/Data Structures
The header declares `nvkm_msppp_new_()` and `g98_msppp_init()`.

## Control Flow
Generation files include this header to construct Falcon engines and reuse G98-style init where appropriate.

## Dependencies
Includes `<engine/msppp.h>`.

## Integration Points
Defines the internal ABI for MSPPP base, G98, GT215, and GF100 files.

## Risks
Only G98 init is exported, so future wrappers needing GF100-style init cannot reuse the local GF100 function without changes.

## Test/Build Signals
Compilation of MSPPP generation files validates the declarations.

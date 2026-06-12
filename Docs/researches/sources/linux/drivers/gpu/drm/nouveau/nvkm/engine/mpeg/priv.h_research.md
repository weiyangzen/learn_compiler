# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/priv.h

## Purpose
Declares private MPEG engine helper functions and object binders shared across generation files.

## Important APIs/Data Structures
The header declares NV31 init/tile/object APIs, `nv40_mpeg_mthd_dma()`, NV50 init/interrupt APIs, and `nv50_mpeg_cclass`.

## Control Flow
Generation wrappers include this header to populate `nvkm_engine_func` tables and to call shared method helpers.

## Dependencies
Includes `<engine/mpeg.h>` and forward-declares `struct nvkm_chan`.

## Integration Points
Serves as the internal ABI between NV31/NV40/NV44/NV50/G84 MPEG files.

## Risks
Prototype drift would break generation wrappers or hide method-callback mismatches.

## Test/Build Signals
Successful compilation of all MPEG files validates the declarations. Runtime signal is correct dispatch to shared init, tile, and interrupt code.

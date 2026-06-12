# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/rm.c

## Purpose
Declares R570 RM implementation descriptors for supported GPU families, wiring the R570 GSP API and selected per-engine APIs into the generic Nouveau RM framework.

## Important APIs/Data Structures
Exports `r570_rm_tu102`, `r570_rm_ga100`, `r570_rm_ga102`, `r570_rm_ad102`, and `r570_rm_gb202` as `struct nvkm_rm_impl` instances. Each descriptor names RM ABI version `570.144` and points to compatible GSP, FIFO, GR, FBSR, display, NVDEC/NVENC/NVJPG/OFA, and other engine hooks as applicable.

## Control Flow
Firmware selection chooses one of these descriptors, then later GSP init and engine construction dereference the function-table members. This file itself only supplies constant tables.

## Dependencies
Depends on `rm/rm.h` and `nvrm/gsp.h`. It also relies on external engine API symbols declared in RM headers.

## Integration Points
Consumed by `tu116.c` and other GSP firmware-interface arrays to select R570 behavior for a specific GPU family and firmware version.

## Risks
Table composition is high impact: a missing or wrong engine hook can silently disable an engine or bind it to an incompatible ABI. Version strings must match available firmware artifacts.

## Test/Build Signals
Build/link signals catch missing symbols. Runtime signals include correct firmware version selection, successful RM startup, and engine availability matching the selected GPU descriptor.

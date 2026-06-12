# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/Kbuild

## Purpose
This Kbuild fragment selects the R535-generation GSP-RM API implementation objects.

## Important APIs/Data Structures
It appends core RM/RPC/control/allocation/client/device objects, BAR/FBSR/VMM/display/FIFO support, and engine-specific CE/GR/NVDEC/NVENC/NVJPG/OFA objects to `nvkm-y`.

## Control Flow
There is no runtime control flow. The build system includes these objects so R535 RM API tables can reference their implementations.

## Dependencies
It depends on the parent RM Kbuild including the R535 fragment and on the matching `nvrm` generated headers used by the source files.

## Integration Points
It integrates R535 RPC/control protocols with generic GSP-RM metadata and NVKM engine/display subsystems.

## Risks
Missing objects break R535 API table linkage. Including objects whose generated headers are unavailable causes build failures.

## Test/Build Signals
The main signal is successful kernel module build with all R535 RM symbols linked.

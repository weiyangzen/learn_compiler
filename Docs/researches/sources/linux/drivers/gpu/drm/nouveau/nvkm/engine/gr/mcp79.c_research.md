# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/mcp79.c

## Purpose
Defines the MCP79 graphics-engine variant as a thin NV50-family wrapper. It selects NV50 init, interrupt, channel, units, and object-class behavior while advertising the MCP79-supported class set.

## Important APIs/Data Structures
The central object is `mcp79_gr`, a `struct nvkm_gr_func`. The exported constructor is `mcp79_gr_new()`, which delegates allocation and base construction to `nv50_gr_new_()`.

## Control Flow
Driver matching calls `mcp79_gr_new()`. That passes `mcp79_gr` into the shared NV50 constructor; runtime operations then flow through `nv50_gr_init()`, `nv50_gr_intr()`, `nv50_gr_chan_new()`, and `nv50_gr_units()`.

## Dependencies
Includes `nv50.h` and `<nvif/class.h>`. It depends on `nv50_gr_object` for object binding and on NVIF class constants such as `NV50_TWOD`, `NV50_COMPUTE`, and `GT200_TESLA`.

## Integration Points
Integrates MCP79 into the nouveau GR engine selection table through the exported constructor. Its `sclass` table exposes userspace-visible graphics and compute classes.

## Risks
The file is mostly declarative, so risk is in an incorrect class list or missing callback. Unlike MCP89, no explicit `tlb_flush` callback is installed.

## Test/Build Signals
Build coverage requires this file to compile against `nv50.h` declarations. Runtime signal is successful GR bring-up and channel/object creation for MCP79-class hardware.

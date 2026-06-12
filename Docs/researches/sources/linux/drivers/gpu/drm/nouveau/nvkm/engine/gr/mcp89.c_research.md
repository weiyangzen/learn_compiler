# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/mcp89.c

## Purpose
Defines the MCP89 integrated-GPU graphics-engine variant as an NV50-family configuration with MCP89/GT21A class exposure and a G84-style TLB flush hook.

## Important APIs/Data Structures
`mcp89_gr` is a `struct nvkm_gr_func` populated with shared NV50 callbacks plus `.tlb_flush = g84_gr_tlb_flush`. `mcp89_gr_new()` is the exported constructor.

## Control Flow
The constructor calls `nv50_gr_new_()` with `mcp89_gr`. The resulting GR engine uses NV50 init, interrupt, channel creation, and unit-query functions, while object binding routes through `nv50_gr_object`.

## Dependencies
Includes `nv50.h` and `<nvif/class.h>`. It depends on shared NV50 GR code and class constants including `GT214_COMPUTE` and `GT21A_TESLA`.

## Integration Points
The class table exposes null, 2D, M2MF, compute, and Tesla classes to the FIFO/object layers. The TLB flush callback integrates with memory-management paths that need graphics-engine invalidation.

## Risks
Incorrect class exposure can let userspace bind methods unsupported by MCP89. The TLB flush callback is hardware-specific and would be risky to remove or substitute.

## Test/Build Signals
Compile-time signal is resolution of `g84_gr_tlb_flush` and NV50 symbols. Runtime signal is successful GR initialization and stable MMU/TLB behavior on MCP89 hardware.

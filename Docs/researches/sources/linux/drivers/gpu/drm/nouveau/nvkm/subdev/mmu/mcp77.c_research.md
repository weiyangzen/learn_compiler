# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/mcp77.c

## Purpose
Defines MCP77 MMU configuration using NV50 memory/VMM helpers with a different page-directory offset from NV50.

## Important APIs/Data Structures
`mcp77_mmu` binds `nv50_mem_new`, `nv50_mem_map`, `mcp77_vmm_new`, `nv50_mmu_kind`, 40-bit DMA, NV50 NVIF classes, `kind_sys = true`, and `pd_offset = 0x0200`.

## Control Flow
Constructor calls `nvkm_mmu_new_()` and delegates behavior to common MMU lifecycle.

## Dependencies
Depends on `mem.h`, `vmm.h`, and `nvif/class.h`.

## Integration Points
Integrates the MCP77 chipset variant into the NV50-class MMU path.

## Risks
The small `pd_offset` difference is hardware significant; copying NV50's offset would corrupt expected page-directory placement.

## Test/Build Signals
Build signal is linkage to `mcp77_vmm_new` and NV50 helpers. Runtime signal is correct page-directory layout on MCP77.

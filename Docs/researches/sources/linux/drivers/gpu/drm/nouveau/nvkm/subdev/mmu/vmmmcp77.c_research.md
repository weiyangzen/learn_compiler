# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmmcp77.c

## Purpose
Defines the MCP77 VMM variant on top of NV50 page-table logic, with different page capability flags for 16 KiB pages.

## Important APIs/Data Structures
Exports `mcp77_vmm_new`. Static `mcp77_vmm` uses `nv50_vmm_join`, `nv50_vmm_part`, `nv50_vmm_valid`, `nv50_vmm_flush`, `page_block = 1 << 29`, and NV50 descriptor arrays.

## Control Flow
Construction calls `nv04_vmm_new_` with the MCP77 function table. All mapping, validation, join, and flush behavior is delegated to NV50 helpers.

## Dependencies
Depends on `vmm.h`, NV50 descriptor arrays/functions, and the NV04 constructor wrapper.

## Integration Points
Fits into chipset selection as a small variant of the NV50 VMM backend. Instance joins update the same joined context list as NV50.

## Risks
The only behavioral difference is page flags; if they are wrong, callers may attempt compressed or unsupported mappings. Otherwise risk is inherited from NV50.

## Test/Build Signals
Build requires NV50 and NV04 VMM symbols. Runtime validation should confirm MCP77 advertises expected page flags and TLB flushes complete under NV50 logic.

# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv50.c

## Purpose
Implements the NV50 VMM backend with 64-bit PTEs, joined instance-memory PDE updates, compression tag handling, and engine-aware TLB invalidation.

## Important APIs/Data Structures
Exports `nv50_vmm_desc_12`, `nv50_vmm_desc_16`, `nv50_vmm_flush`, `nv50_vmm_valid`, `nv50_vmm_part`, `nv50_vmm_join`, and `nv50_vmm_new`. Important state includes `nvkm_vmm_join` entries on `vmm->join`.

## Control Flow
Mapping groups aligned PTE runs by log2 block size and writes repeated 64-bit entries. PDE updates iterate all joined instance memories and write at `pd_offset + pdei * 8`. Validation unpacks NVIF args, resolves aperture, kind, compression tags, and PTE type fields. Flush iterates active engine references and issues engine-specific invalidates, using GR-specific flush if available.

## Dependencies
Depends on FB RAM metadata, timer polling, GR engine helpers, NVIF NV50 argument ABI, memory tag allocation, and NV04 constructor wrapping.

## Integration Points
Base for MCP77. Channel instance memories join/part through this file so future PDE changes propagate to all users.

## Risks
Compression kind must match backing memory type, or bank-swizzle/kind mismatches are rejected. Flush coverage depends on correct engine reference bits and ID mapping.

## Test/Build Signals
Build requires engine and FB symbols. Runtime signals include join/part lifetime tests, compression map validation, engine TLB flush logging, and no stale PDEs after page-table allocation.

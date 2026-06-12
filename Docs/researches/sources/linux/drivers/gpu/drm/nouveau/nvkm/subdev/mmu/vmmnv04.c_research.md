# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv04.c

## Purpose
Implements the earliest NV04-style VMM backend for host-only 4 KiB mappings. It provides the common `nv04_vmm_new_` constructor wrapper used by many later VMM files.

## Important APIs/Data Structures
Exports `nv04_vmm_valid`, `nv04_vmm_new_`, and `nv04_vmm_new`. Internal descriptor callbacks write 32-bit PTEs with present/RW bits and define a single 4 KiB PGT descriptor.

## Control Flow
DMA/SGL iterators write PTEs at an 8-byte header offset. Validation only accepts versionless `nv04_vmm_map_vn` arguments. `nv04_vmm_new` creates the VMM with an 8-byte PD header and writes PCI/RW/PT and limit fields into the page directory.

## Dependencies
Depends on `vmm.h`, NVIF NV04 map/VMM argument headers, and the common `nvkm_vmm_new_` allocator.

## Integration Points
Constructor wrapper `nv04_vmm_new_` is reused by NV41/NV44/NV50 and GF100 family wrappers. It establishes the base ABI and optional page-directory header size.

## Risks
This backend supports only host mappings and assumes simple 32-bit PTE format. Misusing it for later hardware or non-host memory would produce invalid translations.

## Test/Build Signals
Build signals are references from later VMM files. Runtime signals include successful versionless argument parsing and correct PD header initialization for NV04 hardware.

# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgh100.c

## Purpose
Provides the Hopper GH100 VMM backend using MMU version 3 PTE/PDE encodings. It adapts the GP100-style multi-level VMM model to `NV_MMU_VER3_*` fields and adds a second validation path that computes Hopper PCF values.

## Important APIs/Data Structures
Defines GH100-specific PGT, LPT, PD0, and PD1 descriptor callbacks plus `gh100_vmm_valid`, `gh100_vmm`, and `gh100_vmm_new`. It uses generated register-field macros from `nvhw/ref/gh100/dev_mmu.h` and `nvhw/drf.h`.

## Control Flow
PTE writes store address plus `map->type` at `NV_MMU_VER3_PTE__SIZE` stride. PD0 writes paired 128-bit dual PDEs, while higher directories write 64-bit PDEs. `gp100_vmm_valid` parses user arguments and delegates to `gh100_vmm_valid` via `.valid2`, which selects aperture, valid bit, PCF, and kind encoding.

## Dependencies
Depends on shared GF100 unmap/part/aperture helpers, GP100 constructor and argument parser, GV100 join handling, TU102 flush handling, FB memory targets, and GH100 hardware definition headers.

## Integration Points
Integrates with `gp100_vmm_new_` so replay argument handling remains shared. The function table exposes page sizes from 4 KiB through high-level sparse ranges, with 16 KiB and 2 MiB-capable mappings using Hopper descriptors.

## Risks
PCF selection is security and coherency sensitive because it encodes privilege, read-only, atomic, cache, and ATS behavior. Any mismatch between descriptor stride and hardware definitions would corrupt page tables.

## Test/Build Signals
Build requires GH100 nvhw reference headers and linked symbols from GP100/GV100/TU102 VMM files. Runtime validation should cover VRAM, coherent host, non-coherent host, sparse mappings, and BAR-triggered flushes.

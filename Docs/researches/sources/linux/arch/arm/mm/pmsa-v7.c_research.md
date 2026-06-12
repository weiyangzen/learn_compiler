# Research: sources/linux/arch/arm/mm/pmsa-v7.c

## Purpose
Builds and programs ARMv7 PMSA MPU regions for noMMU systems, including RAM truncation to MPU-friendly shapes, optional XIP ROM coverage, and vector/background regions.

## Important APIs/Data Structures
- `struct region { phys_addr_t base, size; unsigned long subreg; }`: represents one MPU region plus disabled subregions.
- `mem[]` and optional `xip[]`: region plans assembled before programming hardware.
- `allocate_region()`, `try_split_region()`: region packing helpers that fit arbitrary ranges into power-of-two MPU entries.
- `pmsav7_adjust_lowmem_bounds()` and `pmsav7_setup()`: exported initialization entry points.

## Control Flow
- `pmsav7_adjust_lowmem_bounds()` probes the MPU minimum region size and maximum region count, optionally reserves entries for XIP and vectors, then walks memblock RAM.
- It only accepts RAM contiguous from `PHYS_OFFSET`; later banks are logged and removed from memblock.
- `allocate_region()` repeatedly tries exact/subregion coverage first, then falls back to smaller aligned power-of-two regions until the range fits or the region budget is exhausted.
- `pmsav7_setup()` programs regions in a fixed order: background, optional XIP ROM, RAM segments, and vectors, using `mpu_setup_region()` to write the data-side and optional instruction-side registers.

## Dependencies
- Memblock enumeration and removal, bit operations, and ARM CP15/MPU register access.
- `mpu_rgn_info` storage from the shared noMMU MM layer.
- ARMv7-M versus classic ARM split is handled through separate register-access helpers.

## Integration Points
- Called from `nommu.c` through `adjust_lowmem_bounds_mpu()` and `mpu_setup()`.
- Populates `mpu_rgn_info`, which other boot or diagnostic code can inspect.
- Relies on `vectors_base` chosen by the noMMU initialization path.

## Risks
- Non-contiguous RAM after `PHYS_OFFSET` is simply discarded, which is safe but can surprise platform bring-up.
- Region packing is constrained by subregion granularity and maximum region count; oversized or oddly aligned RAM can be truncated.
- Programming order matters because early regions can temporarily change cacheability before RAM is re-established.

## Test/Build Signals
- Build path depends on `CONFIG_ARM_MPU`, `CONFIG_CPU_V7M`, and optional `CONFIG_XIP_KERNEL`.
- Practical validation is successful boot with correct reported region count and expected memblock truncation logs when layouts are unsupported.

# Research: sources/linux/arch/arm/mm/pmsa-v8.c

## Purpose
Programs ARMv8 PMSA MPU regions for noMMU systems by carving RAM, I/O, fixed kernel/XIP regions, and optional vector coverage out of the available region slots.

## Important APIs/Data Structures
- `struct range io[]` and `mem[]`: range-set workspaces from `<linux/range.h>`.
- `is_region_fixed()`: reserves the hard-coded XIP and kernel region numbers.
- `pmsav8_adjust_lowmem_bounds()` and `pmsav8_setup()`: exported entry points.
- `pmsav8_setup_ram()`, `pmsav8_setup_io()`, `pmsav8_setup_fixed()`, `pmsav8_setup_vector()`: region-type-specific wrappers over `__pmsav8_setup_region()`.

## Control Flow
- `pmsav8_adjust_lowmem_bounds()` only validates that RAM starts at `PHYS_OFFSET` and drops later banks from memblock if present.
- `pmsav8_setup()` queries the MPU region count, seeds one RAM range and one catch-all I/O range, then subtracts kernel and optional XIP spans from both.
- It records the fixed early-programmed kernel/XIP regions for secondary CPUs, then programs remaining RAM and I/O slices into free region slots.
- On non-v7M builds it also adds a vector region.

## Dependencies
- Memblock internals, range-set helpers `add_range()` and `subtract_range()`, and ARM MPU register access via CP15 or v7M system control block MMIO.
- Shared `mpu_rgn_info` bookkeeping from the broader noMMU MM layer.

## Integration Points
- Dispatched from `nommu.c` when `CPUID_EXT_MMFR0` reports PMSAv8.
- Encodes attribute index choices such as `PMSAv8_RGN_NORMAL` and `PMSAv8_RGN_DEVICE_nGnRnE`, so it bridges the generic memory layout to actual MPU attributes.

## Risks
- The scheme assumes a single contiguous RAM chunk from `memblock.memory.regions[0]`; more complex RAM topologies are deliberately discarded.
- Fixed-region validation depends on matching the early-boot programmed BAR/LAR values exactly; divergence breaks secondary CPU setup.
- Region exhaustion is possible if the kernel, XIP, vectors, RAM fragments, and I/O fragments consume too many slots.

## Test/Build Signals
- Controlled by `CONFIG_ARM_MPU`, `CONFIG_CPU_V7M`, and optional `CONFIG_XIP_KERNEL`.
- Runtime signals are successful secondary CPU bring-up, correct I/O access under MPU protection, and absence of early panic from region validation.

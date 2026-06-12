# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_stolen.c

## Purpose
This file manages BIOS/GPU-reserved stolen memory as i915 memory regions and GEM objects. It initializes stolen system/local-memory ranges, excludes reserved firmware/WOPCM areas, allocates `drm_mm` nodes from stolen space, creates GEM objects backed by fake one-entry scatter-gather tables, and exposes a display-facing stolen-memory interface.

## Important APIs/Data Structures
Key APIs include `i915_gem_stolen_smem_setup()`, `i915_gem_stolen_lmem_setup()`, `i915_gem_object_create_stolen()`, `i915_gem_object_is_stolen()`, and `i915_display_stolen_interface`. Internal helpers manage `intel_stolen_node`, `i915->mm.stolen`, `i915->dsm.stolen`, `i915->dsm.reserved`, and `i915->dsm.usable_size`.

## Control Flow
Initialization validates stolen resource size, disables stolen use for incompatible vGPU/DMAR cases, adjusts old platforms where the GTT sits inside stolen memory, requests the system memory range when applicable, detects reserved top-of-stolen ranges from generation-specific registers, trims the usable region, and initializes a `drm_mm` allocator. Local-memory stolen setup derives DSM base/size from LMEM BAR or registers, handles MTL GMS sizing, determines CPU-visible I/O range, and initializes WC I/O mapping when available.

Object creation allocates or reserves a stolen `drm_mm_node`, initializes a GEM object with stolen ops, marks it contiguous, sets cache coherency, attaches it to the memory region, and pins pages. Page acquisition creates a single scatterlist entry with DMA address equal to stolen base plus offset; release frees the fake table and stolen node. Debug builds may poison stolen memory through GGTT mappings.

## Dependencies
The file depends on platform register definitions, PCI resources, GT/uncore access, LMEM region helpers, DRM memory manager, IO mapping, i915 device feature macros, vGPU/VT-d checks, and display-parent stolen interfaces.

## Integration Points
Stolen memory appears as private `intel_memory_region` instances for system stolen and local stolen. Display code uses `i915_display_stolen_interface` to allocate/reserve stolen nodes for BIOS-to-KMS framebuffer transitions. GEM callers use `i915_gem_object_create_stolen()` for stolen-backed objects.

## Risks
Platform-specific reserved-region detection is fragile; wrong base/size handling can overwrite firmware-reserved memory. Some systems expose stolen memory with off-by-one BIOS resource conflicts. Local stolen memory without CPU-visible I/O cannot back CPU-accessible objects. The fake scatterlist lacks struct pages, so users must respect IOMEM/contiguity assumptions.

## Test/Build Signals
Build signals include many platform register macros and display interface definitions. Runtime signals include boot-time stolen setup logs, skipped stolen region messages, fixed-node reservations, stolen framebuffer reuse, debug GEM poisoning, and creation failures such as `-ENOSPC`, `-ENODEV`, or `-ENXIO`.

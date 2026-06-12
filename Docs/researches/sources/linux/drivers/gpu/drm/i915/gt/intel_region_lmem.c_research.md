# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_region_lmem.c

## Purpose
`intel_region_lmem.c` discovers and initializes the local memory region for discrete Intel GPUs. It sizes LMEM, optionally resizes the PCI BAR, creates an `intel_memory_region`, initializes TTM/io mappings, and reserves special low-memory ranges.

## Important APIs/Data Structures
- `intel_gt_setup_lmem()` is the public entry point and delegates to `setup_lmem()`.
- `intel_region_lmem_ops` defines `.init`, `.release`, and `.init_object` for local memory regions.
- `region_lmem_init()`/`region_lmem_release()` manage write-combined IO mapping and TTM region lifecycle.
- BAR helpers under `CONFIG_64BIT` perform PCI resizable BAR adjustments.
- `get_legacy_lowmem_region()` and `reserve_lowmem_region()` reserve DG1 legacy low memory.

## Control Flow
Setup rejects non-discrete platforms and invalid LMEM BAR resources. It determines LMEM size either from Flat-CCS tile registers or `GEN6_GSMBASE`, resizes the BAR if possible/requested, applies an optional module parameter limit, computes IO aperture size, chooses 64K or 4K minimum page size, creates the memory region, reserves DG1 low memory, and warns when the visible BAR is smaller than LMEM.

## Dependencies
The file depends on PCI resource/reBAR APIs, uncore and MCR register reads, i915 module parameters, memory-region and TTM helpers, LMEM GEM object initialization, and DRM logging.

## Integration Points
GT initialization calls `intel_gt_setup_lmem()` to populate local memory support. GEM/TTM allocations use the resulting `intel_memory_region`. Migration and GTT code depend on LMEM sizing, min page size, and Flat-CCS layout correctness.

## Risks
BAR resizing touches PCI memory decoding and forcewake, so ordering is delicate. Flat-CCS size derivation must correctly subtract stolen CCS memory or LMEM allocations can overlap reserved areas. A reduced BAR means CPU visibility is smaller than total LMEM, affecting mapping behavior. DG1 low-memory reservation must prevent legacy hardware conflicts.

## Test/Build Signals
Build depends on PCI, TTM, and memory-region APIs. Runtime signals include LMEM region creation, BAR resize logs, reduced BAR warnings, and successful LMEM object allocation/migration on discrete GPUs.

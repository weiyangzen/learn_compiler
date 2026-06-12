# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_mocs.c

## Purpose
`intel_mocs.c` defines and programs Memory Object Control State tables for supported Intel GPU generations. These tables determine cacheability and L3/L4 behavior referenced by command streams and context state.

## Important APIs/Data Structures
- `struct drm_i915_mocs_entry` stores one control value, one L3CC value, and a `used` flag.
- `struct drm_i915_mocs_table` describes a selected platform table, entry count, uncached/writeback indices, and fallback index for unused entries.
- Static tables cover SKL/BXT, ICL, TGL/RKL, DG1, generic Gen12, DG2, and MTL/Xe-LPG style MOCS.
- Public APIs are `intel_mocs_init()`, `intel_mocs_init_engine()`, and `intel_set_mocs_index()`.

## Control Flow
`get_mocs_settings()` chooses a table based on platform predicates, validates table size and Gen9 skip-caching constraints, and returns capability flags for global MOCS, per-engine MOCS, and render L3CC. Initialization writes either global MOCS registers or engine-specific MOCS registers, then writes L3CC pairs through normal or MCR multicast MMIO. `intel_set_mocs_index()` stores selected table indices in `gt->mocs` for later command emission.

## Dependencies
The file depends on GT/engine structures, uncore MMIO writes, MCR multicast locking, platform macros, MOCS register definitions, and DRM warning/print helpers.

## Integration Points
GT init calls `intel_mocs_init()` and `intel_set_mocs_index()`. Engine init/reset calls `intel_mocs_init_engine()` under forcewake. Other command emitters, including migration and LRC workaround batches, use `gt->mocs.uc_index` and possibly `wb_index` to encode BLT and workaround MOCS fields.

## Risks
MOCS entries form part of the userspace/hardware ABI on many platforms; changing existing indices can break userspace expectations or coherency. Fallback values for unused/reserved entries must be safe and generation-specific. MCR locking is required for multicast L3CC writes. The file contains duplicate `uc_index = 1` assignment in the DG1 branch, harmless but a maintenance signal.

## Test/Build Signals
Build validates table constants and register names. Runtime signals include successful MOCS programming on init/reset and correct cache behavior for BLT/render/media workloads. Conditional coverage is provided by `selftest_mocs.c`.

# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_hwconfig.c

## Purpose
`intel_guc_hwconfig.c` retrieves the GuC-provided hardware configuration KLV table and stores it in `gt->info.hwconfig` for later i915 queries.

## Important APIs/Data Structures
The public APIs are `intel_gt_init_hwconfig()` and `intel_gt_fini_hwconfig()`. Internal helpers include `__guc_action_get_hwconfig()`, `guc_hwconfig_discover_size()`, `guc_hwconfig_fill_buffer()`, `has_table()`, and `guc_hwconfig_init()`. The main data object is `struct intel_hwconfig`, containing a size and pointer.

## Control Flow
Initialization first checks whether GuC is used and whether the platform should expose a table. It sends a zero-offset/zero-size `INTEL_GUC_ACTION_GET_HWCONFIG` query to discover the byte size, allocates local kernel memory, allocates a temporary GuC-mapped VMA, asks GuC to fill that GGTT buffer, copies the result into the local table, and releases the temporary mapping. Finalization frees and clears the saved table.

## Dependencies
This file depends on GuC MMIO send support, GuC VMA allocation/mapping, GT platform identification, i915 memory copying, and `gt/intel_hwconfig.h`.

## Integration Points
The retrieved KLV blob becomes `gt->info.hwconfig`, consumed by other GT feature discovery paths. It is available only when UC uses GuC and the platform is listed by `has_table()`.

## Risks
The first GuC query returns size as a positive command return value; zero is treated as invalid and `-ENXIO` maps to `-ENOENT`. Any copy failure tears down the table. Platform gating must stay current, or supported hardware may skip HWConfig retrieval.

## Test/Build Signals
Build coverage verifies GuC action constants and allocation helpers. Runtime signals include GuC debug messages for queried size/offset, successful nonzero `hwconfig->size`, and cleanup via `intel_gt_fini_hwconfig()` after errors or teardown.

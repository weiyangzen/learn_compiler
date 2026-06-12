# Research: sources/linux/drivers/iommu/generic_pt/pt_defs.h

## Purpose
This header provides the foundational generic page-table types, feature handling, range/state structures, atomic table installation helpers, and log2 address helpers used by all formats.

## Important APIs/Data Structures
Important definitions include `pt_vaddr_t`, `pt_oaddr_t`, `enum pt_entry_type`, `struct pt_range`, `struct pt_state`, `pt_table_install64()`, `pt_table_install32()`, `pt_feature()`, `pts_feature()`, `PT_WARN_ON`, full-VA log2 helpers, OA log2 helpers, and `pt_top_set()/pt_top_get_level()`.

## Control Flow
Runtime flow is mostly in small helpers. Table install helpers use release compare-exchange so racing mappers can safely publish newly zeroed lower tables. Feature helpers combine compile-time supported features, forced features, and runtime `common->features`. Top-table helpers encode a pointer and top level into `common->top_of_table`.

## Dependencies
It depends on `linux/generic_pt/common.h`, Linux atomic/bit/types helpers, Kconfig state, and `pt_log2.h`. It must be included after format-specific type definitions when a format overrides `pt_vaddr_t`, `pt_oaddr_t`, or `pt_write_attrs`.

## Integration Points
Every format and generic walker uses these structures. `pt_iter.h` builds range walking on top of `pt_range`/`pt_state`, and `iommu_pt.h` uses atomic installation and feature logic during map/unmap.

## Risks
Header inclusion order is critical. Feature expansion under `DEBUG_GENERIC_PT` deliberately changes supported feature masks for test coverage. Pointer/level packing in `top_of_table` depends on alignment and `PT_TOP_LEVEL_BITS`.

## Test/Build Signals
Static assertions validate log2 helper assumptions. KUnit bitops, level, and map/unmap tests exercise range structures, feature behavior, and atomic install assumptions.

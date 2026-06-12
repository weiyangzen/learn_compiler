# Research: sources/linux/drivers/gpu/drm/xe/xe_pat.c

## Purpose
`xe_pat.c` selects and programs the Xe Page Attribute Table for each supported graphics platform. It translates generic cache levels into hardware PAT indices, programs GT registers, and exposes debug dump paths for both hardware and software PAT state.

## Important APIs/Data Structures
- `struct xe_pat_ops` abstracts platform-specific PAT programming and dump behavior.
- Platform tables such as `xelp_pat_table`, `xehpc_pat_table`, `xelpg_pat_table`, `xe2_pat_table`, `xe3_lpg_pat_table`, `xe3p_lpg_pat_table`, and `xe3p_xpc_pat_table` encode cache, coherency, compression, class-of-service, and policy bits.
- `xe_pat_init_early()` fills `xe->pat` with the selected ops, table, special ATS/PTA entries, entry count, and `XE_CACHE_*` index mapping.
- `xe_pat_init()` programs a GT unless the device is an SR-IOV VF.
- `xe_pat_index_get_coh_mode()`, `xe_pat_index_get_comp_en()`, and `xe_pat_index_get_l3_policy()` let other memory-management code inspect a PAT index.
- `xe_pat_dump()` and `xe_pat_dump_sw_config()` print hardware or configured PAT state through `drm_printer`.

## Control Flow
Early device setup calls `xe_pat_init_early()`, which branches by graphics version and platform, then asserts the required ops are present. Later GT initialization calls `xe_pat_init()`; media and graphics GTs use different register paths on newer platforms. Programming writes all table entries, then optional ATS and per-GT PTA entries. Dump paths acquire forcewake, read the platform-specific PAT registers through direct MMIO or MCR access, and decode fields with platform-specific formatting.

## Dependencies
This file depends on Xe register definitions, MMIO and MCR helpers, forcewake, GT type helpers, platform feature macros, workarounds, SR-IOV mode checks, and UAPI cache-level concepts from `xe_drm.h`. Its output is consumed by page-table encoding and BO/cache policy code through `xe->pat.idx` and the query helpers.

## Integration Points
- `xe_pci.c` and device initialization provide platform/version fields used for PAT selection.
- `xe_pt.c` uses `xe->pat.idx` and PAT query helpers when encoding PTEs.
- Debugfs and diagnostic paths can call the dump helpers.
- SR-IOV VFs skip programming because the PF or firmware owns these registers.

## Risks
- A missing or wrong platform branch can silently choose invalid cache/coherency behavior; this file deliberately errors on unknown newer platforms.
- Xe2/Xe3 compression and coherency combinations are subtle, especially for userptr and imported dma-buf CCS state.
- Media-vs-primary GT register access is easy to invert because MCR usage differs by platform generation.
- Out-of-range PAT indices only warn before indexing the table, so callers must validate user-provided indices elsewhere.

## Test/Build Signals
- Compile coverage validates table symbols, register macros, and ops shape.
- Runtime probe assertions catch absent dump/program hooks for supported platforms.
- PAT dump output provides manual verification of register programming.
- Platform bring-up, VM bind, display scanout, compression, and coherency tests are the meaningful behavioral signals.

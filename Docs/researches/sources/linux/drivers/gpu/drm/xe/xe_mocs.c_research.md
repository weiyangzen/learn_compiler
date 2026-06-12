# Research: sources/linux/drivers/gpu/drm/xe/xe_mocs.c

## Purpose
`xe_mocs.c` defines and programs Memory Object Control State tables for supported Xe platforms. It selects platform-specific cacheability/coherency entries, writes global MOCS and L3 cache-control registers, and can dump programmed state.

## Important APIs/Data Structures
Internal `struct xe_mocs_entry` stores control and L3CC values plus a used flag. `struct xe_mocs_ops` supplies dump behavior, and `struct xe_mocs_info` carries selected ops, table size, table pointer, register count, and important indices such as uncached, write-back, and unused-entry defaults. Public APIs are `xe_mocs_init_early()`, `xe_mocs_init()`, and `xe_mocs_dump()`.

## Control Flow
`get_mocs_settings()` selects a table and ops based on `xe->info.platform`, fills cache indices, sets flags for global and LNCF MOCS programming, and asserts basic table consistency. Early init stores UC/WB indices in the GT. Full init skips SR-IOV VFs, then writes global MOCS and LNCF tables if required. Dump acquires runtime PM and forcewake, then dispatches to the platform dump op.

## Dependencies
The file depends on Xe platform types, GT/MMIO/MCR register access, forcewake, runtime PM, SR-IOV checks, DRM printer output, and register definitions in `regs/xe_gt_regs.h`.

## Integration Points
GT initialization calls this before GuC initialization because MOCS affects GuC memory transactions. Other subsystems can read `gt->mocs.uc_index` and `gt->mocs.wb_index` for PTE/PAT or command programming choices. Debug and test infrastructure can call `xe_mocs_dump()`.

## Risks
Platform table selection errors can cause invalid cacheability or coherency behavior. Undefined entries are filled from `unused_entries_index`, so that index must be valid and intentionally chosen. MCR-vs-MMIO register routing depends on GT type and platform. SR-IOV VFs intentionally do not program MOCS.

## Test/Build Signals
The file includes `tests/xe_mocs.c` under `CONFIG_DRM_XE_KUNIT_TEST`. Runtime dump requires forcewake and can return `-ETIMEDOUT`. Build coverage should include platforms in every switch case and SR-IOV configurations.

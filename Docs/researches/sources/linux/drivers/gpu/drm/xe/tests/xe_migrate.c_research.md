# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_migrate.c

## Purpose
This live KUnit file tests Xe migration engine behavior for page table updates, buffer clears, copies across memory regions, and CCS validation.

## Important APIs/Data Structures
Important helpers include `sanity_fence_failed()`, `run_sanity_job()`, `test_copy()`, `xe_migrate_sanity_test()`, `blt_copy()`, `test_migrate()`, `test_clear()`, and `validate_ccs_test_run_tile()`. It uses `struct xe_bb`, migration batch helpers, BO resources/cursors, DMA fences, and PTE update helpers.

## Control Flow
The sanity path builds migration batch buffers, emits PTE updates, submits jobs, waits for fences, and checks memory contents. Copy/clear paths allocate source/destination BOs in system or VRAM, run migration or BLT operations, and verify first/last offsets. CCS validation exercises compressed metadata copy/clear behavior where supported.

## Dependencies
It depends on live devices, KUnit, Xe KUnit helpers, PCI live-device generation, BO allocation/mapping, migration engine APIs, scheduler jobs, runtime PM, and batch-buffer helpers.

## Integration Points
The file exports `xe_migrate_test_suite` for live test registration. It also exercises `xe_bb` creation/submission through migration jobs, tying migration command generation to scheduling.

## Risks
Live migration tests are sensitive to memory topology, VRAM availability, page size modes, fence timeouts, and platform CCS support. Incorrect cleanup after failed submissions can leave pinned BOs or mappings.

## Test/Build Signals
Suite name is `xe_migrate`. Passing signals include completed fences, correct PTE writes, zeroed clears, copied data patterns across system/VRAM, and valid CCS metadata behavior.

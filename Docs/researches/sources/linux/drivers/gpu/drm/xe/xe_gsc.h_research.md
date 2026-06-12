# Research: sources/linux/drivers/gpu/drm/xe/xe_gsc.h

## Purpose
`xe_gsc.h` declares the public GSC firmware-management interface used by GT and uC initialization, reset handling, debugfs, and interrupt routing.

## Important APIs and Data Structures
The header forward-declares `struct xe_gsc`, `struct xe_gt`, `struct xe_hw_engine`, and `struct drm_printer`. It exposes initialization (`xe_gsc_init`, `xe_gsc_init_post_hwconfig`), load and stop coordination (`xe_gsc_load_start`, `xe_gsc_wait_for_worker_completion`, `xe_gsc_stop_prepare`), interrupt handling (`xe_gsc_hwe_irq_handler`), reset workaround support (`xe_gsc_wa_14015076503`), and status printing (`xe_gsc_print_info`).

## Control Flow
The declarations reflect the GSC lifecycle: early firmware descriptor setup, post-hwconfig resource allocation, asynchronous load start, worker flush/stop preparation, interrupt-to-workqueue handoff, and debug/status reporting.

## Dependencies
The header only needs `linux/types.h` and forward declarations. Implementations depend on the larger Xe GT, firmware, MMIO, and proxy subsystems, but consumers can include this header without pulling those definitions directly.

## Integration Points
`xe_gt.c` uses the reset workaround and overall uC lifecycle through this API. `xe_gsc_debugfs.c` uses `xe_gsc_print_info`. Hardware engine IRQ code can call `xe_gsc_hwe_irq_handler` for GSCCS interrupt vectors.

## Risks
Because the header hides the structure definitions, users must respect lifecycle ordering supplied by the implementation. Calling load, stop, or print helpers before `xe_gsc_init_post_hwconfig` can encounter unavailable queues/workqueues unless the implementation guards it.

## Test and Build Signals
Successful compilation verifies that users only need forward declarations. Runtime validation comes indirectly from GSC firmware load, GT reset, and debugfs paths that consume these declarations.

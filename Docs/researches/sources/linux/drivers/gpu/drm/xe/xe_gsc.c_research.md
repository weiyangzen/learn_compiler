# Research: sources/linux/drivers/gpu/drm/xe/xe_gsc.c

## Purpose
`xe_gsc.c` owns Graphics Security Controller firmware initialization for the Xe driver. It stages the firmware image into GSC private memory, submits the GSCCS firmware-load command, queries the compatibility version through the GSC HECI packet path, starts the software proxy, handles GSC reset-complete interrupts, and exposes status printing for debugfs.

## Important APIs and Data Structures
The public entry points are `xe_gsc_init`, `xe_gsc_init_post_hwconfig`, `xe_gsc_load_start`, `xe_gsc_wait_for_worker_completion`, `xe_gsc_stop_prepare`, `xe_gsc_hwe_irq_handler`, `xe_gsc_wa_14015076503`, and `xe_gsc_print_info`. The implementation centers on `struct xe_gsc`, especially `fw`, `private`, `q`, `wq`, `work`, `lock`, and `work_actions`. Firmware status is tracked through `struct xe_uc_fw`; submission uses `struct xe_exec_queue`, `struct xe_bb`, `struct xe_sched_job`, and DMA fences.

## Control Flow
Initialization sets the firmware type, work item, and lock, rejects non-media GTs when a media GT exists, initializes the uC firmware descriptor, and initializes the proxy when available. Post-hwconfig setup allocates a 4 MiB stolen/GGTT private BO, creates a permanent kernel GSCCS queue, creates an ordered workqueue, and marks the firmware loadable. `xe_gsc_load_start` either observes an already-loaded GSC or schedules `GSC_ACTION_FW_LOAD`. The worker takes runtime PM and GSC forcewake, executes reset-complete handling, firmware upload, and proxy requests according to the action mask. Firmware upload copies the blob into private memory, submits `GSC_FW_LOAD`, waits for `HECI1_FWSTS1_INIT_COMPLETE`, queries compatibility version with `xe_gsc_pkt_submit_kernel`, checks version requirements, updates firmware status, restores GT frequency, attempts HuC authentication through GSC, and starts the proxy.

## Dependencies
This file depends on Xe BO mapping and GGTT pinning, BB/job submission, exec queues, forcewake, runtime PM, MMIO, GSC and GT registers, uC firmware helpers, HuC auth, GT MCR writes, GT frequency restore, and GSC proxy/submit helpers. It also consumes platform workaround metadata from generated WA headers.

## Integration Points
GT initialization calls the init and post-hwconfig paths through the uC stack. GT reset calls `xe_gsc_wa_14015076503` before and after reset. GSCCS interrupt handling routes `GSC_ER_COMPLETE` into the GSC workqueue. Debugfs calls `xe_gsc_print_info`. HuC authentication is retried after GSC firmware transfer. Proxy startup hands CSME/GSC traffic to `xe_gsc_proxy.c`.

## Risks
Firmware load is asynchronous and depends on ordered work, runtime PM, forcewake, and GSCCS queue lifetime. Interrupted load or proxy init requires FLR for full recovery, so stop paths wait for proxy init completion. The memcpy staging path is a temporary workaround for migration-copy limitations with stolen memory. Timeout values gate firmware load, packet submission, and ER-complete handling; incorrect values can wedge the device or falsely fail load. Work action bits are protected by a spinlock, but the worker snapshots and clears the mask, so new actions must requeue work correctly. Loaded GSC owns memory until FLR, which is why final teardown marks `needs_flr_on_fini`.

## Test and Build Signals
Build coverage requires `CONFIG_DRM_XE` with GSC-capable platforms and the GSCCS engine definitions. Runtime signals include GSC firmware status transitions, `found GSC cv...` logging, successful `gsc_info` debugfs output, HuC auth behavior, proxy init completion, and absence of GT wedge on GSCI timer errors. Reset testing should cover GSC-loaded and GSC-not-loaded paths, including workaround 14015076503.

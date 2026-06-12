# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispstat.c

## Purpose
`ispstat.c` implements the shared statistics-engine core for OMAP3 ISP blocks such as H3A AF, H3A AEWB, and histogram. It manages DMA/coherent buffers, configuration updates, enable/disable state transitions, statistics delivery to userspace, V4L2 events, and ISR-side buffer processing.

## Important APIs/Data Structures
The exported functions include `omap3isp_stat_config()`, `omap3isp_stat_request_statistics()`, the time32 compatibility wrapper, enable/stream/suspend/resume helpers, ISR entry points, event subscription, entity registration, initialization, and cleanup. The implementation uses `struct ispstat`, `struct ispstat_buffer`, `struct ispstat_ops`, and `struct ispstat_generic_config` from `ispstat.h`. Internal constants such as `MAGIC_SIZE`, `MAGIC_NUM`, `AF_EXTRA_DATA`, and `NUM_H3A_RECOVER_BUFS` encode hardware workarounds and buffer-corruption detection.

## Control Flow
Configuration is serialized by `ioctl_lock`, validated by module-specific `ops->validate_params`, sized for normal and recovery cases, allocated with coherent DMA buffers, and committed through `ops->set_params`. Enable requests move through `ISPSTAT_DISABLED`, `ENABLING`, `ENABLED`, `DISABLING`, and `SUSPENDED` states. Frame-sync calls `isp_stat_try_enable()`, which selects an active buffer, writes magic sentinels, sets up registers, and enables hardware. The ISR disables the statistics block, optionally lets module-specific code finish or DMA-copy data, queues or discards the active buffer, applies normal or recovery configuration, re-enables hardware if appropriate, and queues a V4L2 event.

## Dependencies
This file depends on Linux DMA mapping, scatter-gather, allocation, timekeeping, and user-copy APIs. It calls module-specific callbacks through `struct ispstat_ops` and uses ISP-wide locking and media/V4L2 infrastructure through local ISP headers. It conditionally handles DMAengine-backed statistics by checking whether `stat->dma_ch` is present.

## Integration Points
Module-specific statistics drivers provide `validate_params`, `set_params`, `setup_regs`, `enable`, `busy`, and optional `buf_process` operations. Userspace receives statistics through private request ioctls using `omap3isp_stat_request_statistics()` and gets readiness/error notifications through V4L2 events. The ISP pipeline supplies frame numbers through `to_isp_pipeline(&stat->subdev.entity)`, and frame-sync/SBL-overflow hooks are called by the broader interrupt handling path.

## Risks
Several paths deliberately work around hardware issues: H3A overflow recovery, AF extra paxel data, ignored buffers after overflow, and magic-word validation. These make buffer sizing and state transitions fragile. `stat_lock`, `ioctl_lock`, `buf_processing`, and `locked_buf` protect different phases of userspace copy, ISR processing, and configuration; regressions can cause use-after-free, corrupted data exposure, or missed disable completion. The `isp_stat_buf_next()` area has unusual control-flow formatting, so edits there deserve close compiler and behavior scrutiny.

## Test/Build Signals
Build signals include successful compilation of all statistics users with DMA, V4L2 event, and compatibility ioctl support. Runtime signals include valid buffer allocation for each statistics configuration, correct `config_counter` propagation, statistics copies with matching timestamps/frame numbers, V4L2 events on good and error frames, SBL-overflow recovery without invalid memory access, and clean streamoff while histogram/DMA processing is in flight.

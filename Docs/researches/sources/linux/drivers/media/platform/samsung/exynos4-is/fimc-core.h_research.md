# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-core.h

## Purpose
This header defines the shared FIMC host-driver types, constants, state bits, helper macros, inline functions, and cross-file prototypes used by capture, mem2mem, and platform-driver code.

## Important APIs/data structures
Major structures include `fimc_dma_offset`, `fimc_effect`, `fimc_scaler`, `fimc_addr`, `fimc_vid_buffer`, `fimc_frame`, `fimc_m2m_device`, `fimc_vid_cap`, `fimc_pix_limit`, `fimc_variant`, `fimc_drvdata`, `fimc_dev`, `fimc_ctrls`, and `fimc_ctx`. Important enums define device state bits, data paths, and color formats. Inline helpers cover file-to-context lookup, frame bounds/crop setup, format-depth calculation, context state, tiled/JPEG format detection, alpha masks, frame selection, and capture queue manipulation.

## Control flow
The header itself has only inline helper flow. Queue helpers add/pop capture buffers from pending and active lists while updating `active_buf_cnt`. State helpers set/check context bits under `fimc->slock`. `ctx_get_frame()` maps V4L2 buffer types to source or destination frames depending on context mode.

## Dependencies
It depends on Linux platform, regmap, scheduler, spinlock, type, V4L2, IO, and media/vb2/mem2mem headers, plus Exynos FIMC driver-interface definitions.

## Integration points
All listed FIMC host files include this header directly or indirectly. It exports prototypes for `fimc-core.c`, capture registration and IRQ handling, mem2mem job completion, and optional syscon lookup.

## Risks
Because this header centralizes shared state layouts, incompatible changes affect multiple driver modes. Queue helper comments require callers to hold `fimc->slock`; violating that would corrupt capture queues. `ctx_get_frame()` rejects output queues for capture contexts, so callers must pass the correct V4L2 type.

## Test/build signals
Build signals are widespread: any type or prototype mismatch breaks FIMC capture, mem2mem, or platform driver compilation. Runtime signals include correct state-bit arbitration between mem2mem and capture, valid queue accounting, and consistent format/crop state visible across ioctl and register-programming paths.

# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-core.c

## Purpose
This file implements shared FIMC host-driver functionality: supported formats, scaler math, DMA address preparation, V4L2 control handling, format helpers, clock management, IRQ dispatch, platform-device probe/remove, runtime/system PM, and SoC variant data.

## Important APIs/data structures
Public APIs include `fimc_get_format()`, `fimc_find_format()`, `fimc_check_scaler_ratio()`, `fimc_set_scaler_info()`, `fimc_prepare_addr()`, `fimc_prepare_dma_offset()`, `fimc_set_yuv_order()`, `fimc_ctrls_create()`, `fimc_ctrls_delete()`, `fimc_ctrls_activate()`, `fimc_alpha_ctrl_update()`, `__fimc_get_format()`, `fimc_adjust_mplane_format()`, `fimc_register_driver()`, and `fimc_unregister_driver()`. The static `fimc_formats[]` table is the central format capability database.

## Control flow
The IRQ handler clears hardware IRQs and dispatches either mem2mem completion or capture interrupt handling based on device state bits. Scaler setup calculates prescaler/main-scaler ratios and copy-mode flags from source/destination frames and rotation. DMA address preparation maps vb2 plane DMA addresses into Y/Cb/Cr addresses, including packed single-plane decomposition. Probe parses DT or platform data, initializes locks/queues/clocks/registers/IRQ, creates the capture subdev, enables runtime PM, and configures DMA segment size. PM paths stop or resume either capture or mem2mem operation based on current state.

## Dependencies
The file depends on V4L2/vb2 APIs, Linux platform/OF/clock/runtime-PM/IRQ facilities, FIMC register helpers, media-device helpers, and the structures declared in `fimc-core.h`.

## Integration points
It is the core implementation used by `fimc-capture.c` and the sibling FIMC mem2mem implementation. The platform driver binds compatible strings such as `samsung,s5pv210-fimc`, `samsung,exynos4210-fimc`, and `samsung,exynos4212-fimc`.

## Risks
Scaler limits and alignment calculations affect both capture and mem2mem correctness. DMA address decomposition assumes format metadata exactly matches memory layout. PM suspend waits for hardware completion and can return `-EAGAIN` if the interrupt does not arrive. Device-tree parsing rejects LCD writeback nodes and requires `samsung,pix-limits`.

## Test/build signals
Build signals include platform-driver registration and references from capture/mem2mem code. Runtime signals include successful probe, IRQ handling for both FIMC modes, V4L2 controls updating context state, expected format enumeration, scaler-ratio rejection for unsupported transforms, and clean runtime suspend/resume under active streaming.

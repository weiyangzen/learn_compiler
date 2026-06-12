# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_drv.c

## Purpose

This file is the MediaTek encoder platform and video-device driver. It probes hardware resources, selects firmware transport and SoC-specific capabilities, registers the V4L2 mem2mem video device, handles encoder IRQs, creates and destroys per-file contexts, and owns module registration.

## Important APIs/Data Structures

- Static format arrays define supported raw output formats and encoded capture formats for H.264 and VP8.
- `mtk_vcodec_enc_irq_handler()` reads and acknowledges encoder interrupt status and wakes the active context.
- `fops_vcodec_open()` allocates `mtk_vcodec_enc_ctx`, initializes V4L2 file handle, controls, mem2mem context, defaults, firmware loading, and context-list membership.
- `fops_vcodec_release()` releases mem2mem/backend/control/file-handle resources, cancels pending work, removes the context from the device list, and frees it.
- `mtk_vcodec_probe()` allocates device state, selects VPU/SCP firmware handler, maps registers, requests IRQ, initializes V4L2/m2m/workqueue/debugfs, and registers `/dev/video*`.
- SoC pdata entries describe supported formats, bitrate range, core id, extended message format, and 34-bit IOVA use.

## Control Flow

- Probe reads `mediatek,vpu` or `mediatek,scp`, initializes clocks and runtime PM, maps the encoder register resource, requests a no-auto-enable IRQ, initializes locks, registers V4L2 and mem2mem devices, creates an ordered workqueue, and registers the video device.
- Open creates an encoder instance, sets up controls and queues, loads firmware on the first open, retrieves encoder capability, and links the context into `ctx_list`.
- IRQ handling obtains `dev->curr_ctx` under `irqlock`, checks the configured core id, reads status, writes acknowledgements for each active bit, and wakes `ctx->queue[0]`.
- Release tears down the instance and explicitly cancels `encode_work` to prevent use-after-free after mem2mem completion.
- Remove reverses workqueue, mem2mem, video, debugfs, V4L2, PM, and firmware resources.

## Dependencies

- Linux platform, OF, IRQ, runtime PM, and module infrastructure.
- V4L2 device/video/mem2mem/event APIs and videobuf2 DMA-contig support.
- Common MediaTek firmware, interrupt, debugfs, and utility helpers.
- Frontend operation tables from `mtk_vcodec_enc.c` and PM setup from `mtk_vcodec_enc_pm.c`.

## Integration Points

- OF compatible strings select MT8173 AVC, MT8173 VP8, MT8183, MT8188, MT8192, or MT8195 pdata.
- The video device uses `mtk_venc_ioctl_ops`, `mtk_venc_m2m_ops`, and file operations in this file.
- Firmware capability discovered at first open influences frame-size limits and controls in the frontend.
- IRQ completion integrates with backend wait paths via `wake_up_enc_ctx()`.

## Risks

- `mtk_vcodec_enc_irq_handler()` assumes a valid current context for logging and wakeup; unexpected IRQs without `curr_ctx` could be fragile.
- Error unwind must match resources initialized during probe; a wrong unwind target can leak or double-unregister video resources.
- Firmware selection depends on devicetree phandles and compatible data; missing or mismatched properties fail probe.
- Context release races are mitigated by `cancel_work_sync()`, and future worker changes must preserve that lifetime guarantee.
- Core id is stored in an unsigned pdata field but checked for `< 0` in the IRQ handler, making that half of the validation ineffective.

## Test/Build Signals

- Probe should register an encoder video node and log the selected core id for supported compatibles.
- Open should load firmware once and populate `enc_capability`.
- IRQ-driven encode tests should show expected status bits and wake waiters.
- Remove/unbind and repeated open/close tests should detect workqueue or context lifetime leaks.

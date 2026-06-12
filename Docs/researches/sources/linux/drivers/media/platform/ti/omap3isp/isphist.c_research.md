# Research: sources/linux/drivers/media/platform/ti/omap3isp/isphist.c

## Purpose

`isphist.c` implements the OMAP3 ISP histogram statistics block. It validates histogram region/bin/white-gain configuration, programs histogram registers, clears and reads the internal histogram memory, optionally transfers results through DMA, exposes V4L2 stat ioctls, and registers the histogram stat subdevice through `ispstat`.

## Important APIs/Data Structures

- `hist_ops` provides `validate_params`, `set_params`, `setup_regs`, `enable`, `busy`, and `buf_process` callbacks to `ispstat`.
- `struct omap3isp_hist_config` is the user/private configuration object stored in `hist->priv`.
- `hist_get_buf_size()` derives output size from selected bins and number of regions.
- `hist_buf_dma()` and `hist_buf_pio()` are alternate readout paths for `ISPHIST_DATA`.
- `hist_ioctl()` handles `VIDIOC_OMAP3ISP_HIST_CFG`, stat request ioctls, and stat enable.
- Public lifecycle functions are `omap3isp_hist_init()` and `omap3isp_hist_cleanup()`.

## Control Flow

Initialization allocates config storage, requests any DMA slave-capable channel when `HIST_CONFIG_DMA` is enabled, falls back to PIO if DMA is unavailable except probe deferral, assigns stat ops/event type, and initializes the "histogram" stat node. Userspace config validation checks CFA mode, region count, region coordinate masks/order, and bin limits as a function of region count. Set-params compares active and new config, copies changed config, normalizes zero accumulated frames to one, marks update pending, and recalculates buffer size.

When setup is needed, `hist_setup_regs()` composes `ISPHIST_CNT`, white-balance gain, and up to four horizontal/vertical region registers, resets histogram memory, writes registers, advances config generation, and records buffer size. Interrupt-side buffer processing rejects error/disabled states, waits for the configured number of accumulated frames, then uses DMA or PIO to copy histogram memory and resets the accumulation counter.

DMA readout programs `ISPHIST_ADDR`, sets `ISPHIST_CNT_CLEAR`, configures a memory transfer from the histogram data register, submits an async DMA descriptor, and finishes in `hist_dma_cb()`. PIO readout loops over the data register directly and clears the clear bit afterward.

## Dependencies

The file depends on `isp.h` for register access, flushing, DMA completion notification, and stat integration; `ispreg.h` for histogram registers; `isphist.h` for init prototypes and input bit width; Linux DMAengine; Linux delay/device/slab/uaccess APIs; and the `ispstat` framework provided through `isp.h` include relationships.

## Integration Points

Histogram state lives in `isp->isp_hist` and emits `V4L2_EVENT_OMAP3ISP_HIST`. The code calls `omap3isp_stat_dma_isr()` after DMA completion and `omap3isp_hist_dma_done()` to notify the ISP core. It uses common stat stream/config/request ioctls and can share pipeline timing with the CCDC-fed statistics path.

## Risks

DMA transfer setup uses `src_maxburst = hist->buf_size / 4`; unusual buffer sizes or DMAengine limitations may force PIO fallback or failures. Region and bin constraints are interdependent, so extending bin modes requires revisiting maximum buffer sizes and validation. The source snapshot shows an extra-looking brace after the PIO loop; build testing should catch this if it exists in the compiled file. `hist_set_params()` copies the config before normalizing `user_cfg->num_acc_frames`, so review is needed to ensure zero accumulation frames are normalized in the stored config as intended.

## Test/Build Signals

Build signals include successful DMAengine and histogram register macro compilation. Runtime signals include histogram stat node registration, DMA channel acquisition or explicit PIO fallback warning, valid config ioctl behavior for region/bin combinations, correct accumulated-frame delay before buffers are returned, DMA callback invocation when DMA is used, and clean DMA channel release on cleanup.

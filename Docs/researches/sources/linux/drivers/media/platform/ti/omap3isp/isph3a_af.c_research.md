# Research: sources/linux/drivers/media/platform/ti/omap3isp/isph3a_af.c

## Purpose

`isph3a_af.c` implements the H3A autofocus statistics engine. It validates paxel, IIR filter, horizontal median filter, RGB position, A-law, and focus-value mode settings; programs AF H3A registers; computes buffer sizes; exposes AF/stat V4L2 ioctls; and registers/cleans up the AF statistics subdevice through `ispstat`.

## Important APIs/Data Structures

- `h3a_af_ops` provides `validate_params`, `set_params`, `setup_regs`, `enable`, and `busy` callbacks for `ispstat`.
- `struct omap3isp_h3a_af_config` is the active and recovery config object.
- `h3a_af_get_buf_size()` computes statistics size as horizontal paxel count times vertical paxel count times `OMAP3ISP_AF_PAXEL_SIZE`.
- `h3a_af_ioctl()` handles `VIDIOC_OMAP3ISP_AF_CFG`, stat request ioctls, and stat enable.
- Public lifecycle functions are `omap3isp_h3a_af_init()` and `omap3isp_h3a_af_cleanup()`.

## Control Flow

Initialization allocates active and recovery configs, seeds a minimal valid recovery paxel configuration, validates it, stores it in `recover_priv`, and initializes the stat subdevice named "AF". Userspace configuration flows through `omap3isp_stat_config()`: validation checks paxel counts, even width/height/line increment, start ranges, IIR coefficient bounds, IIR start, and a documented hardware corruption case for 12-pixel paxels with more than nine windows. Set-params compares the current and requested config, copies the whole config when anything changes, increments config generation, marks update pending, and recalculates internal buffer size.

At setup time, the active DMA buffer address is written to `ISPH3A_AFBUFST`. If an update is pending, the code writes paxel size/count/start, IIR horizontal start, two coefficient sets, final coefficients, and AF PCR fields for RGB position, focus mode, A-law, and median filter. Enable/disable toggles `ISPH3A_PCR_AF_EN` and the AF subclock. Busy reads `ISPH3A_PCR_BUSYAF`.

## Dependencies

The file depends on `isp.h` for H3A register access and subclock helpers, `isph3a.h` for AF bit shifts/masks and lifecycle declarations, `ispstat.h` for common statistics node behavior, Linux slab allocation, and V4L2 subdev/event APIs.

## Integration Points

AF attaches to `isp->isp_af` and emits `V4L2_EVENT_OMAP3ISP_AF`. It shares the H3A PCR register and H3A memory block with AEWB, but uses distinct AF buffer/start/window/coefficient registers. All userspace buffer requests and stream toggles are delegated to `ispstat`.

## Risks

Coefficient indexing assumes `OMAP3ISP_AF_NUM_COEF` has the expected 11 entries and writes pairs for indexes 0..9 plus index 10 separately. Register updates share H3A PCR with AEWB, so `AF_PCR_MASK` must remain scoped to AF configuration bits. The source contains duplicated comment text in `h3a_af_set_params()`, which is harmless but signals that nearby hand-edited logic should be reviewed carefully. The hardware-specific 12-pixel paxel corruption rule is easy to lose in refactors.

## Test/Build Signals

Build signals include successful compilation against AF UAPI limits and H3A register definitions. Runtime signals include the "AF" stat node registering, recovery config validation, AF config ioctl accepting valid paxel/IIR settings and rejecting invalid ones, expected buffer size in stat requests, AF subclock enable/disable, and no interference with AEWB PCR bits.

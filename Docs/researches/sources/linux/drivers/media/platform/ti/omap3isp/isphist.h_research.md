# Research: sources/linux/drivers/media/platform/ti/omap3isp/isphist.h

## Purpose

`isphist.h` declares the private histogram module interface for the OMAP3 ISP driver. It exposes the CCDC input bit width used for bin-shift calculations and the histogram lifecycle functions used by the ISP core.

## Important APIs/Data Structures

- `ISPHIST_IN_BIT_WIDTH_CCDC` defines the 10-bit CCDC input width assumed by `hist_setup_regs()` when selecting shifts for 256, 128, 64, or 32 histogram bins.
- `struct isp_device` is forward-declared for lifecycle functions.
- `omap3isp_hist_init(struct isp_device *isp)` initializes the histogram stat node and optional DMA channel.
- `omap3isp_hist_cleanup(struct isp_device *isp)` releases DMA resources and cleans up the stat node.

## Control Flow

The header does not implement flow. In the driver lifecycle, the ISP core calls `omap3isp_hist_init()` during module setup and `omap3isp_hist_cleanup()` during teardown. The implementation then delegates stream/config/request behavior to `ispstat`.

## Dependencies

The header includes `<linux/omap3isp.h>` for userspace histogram config definitions and limits. The implementation also relies on `ispreg.h` for register offsets and `ispstat` definitions through the broader ISP driver headers.

## Integration Points

The histogram module is one of the ISP statistics engines alongside H3A AF and AEWB. It is embedded in `struct isp_device` as `isp_hist`, emits `V4L2_EVENT_OMAP3ISP_HIST`, and uses the bit-width constant here to translate CCDC samples into selected histogram bin counts.

## Risks

The fixed `ISPHIST_IN_BIT_WIDTH_CCDC` value assumes a 10-bit histogram input from CCDC. If future paths feed different bit depths into HIST, this header-level constant would cause wrong bin shifts unless made format-aware. The closing comment says `OMAP3_ISP_HIST` while the guard is `OMAP3_ISP_HIST_H`, a cosmetic mismatch but worth preserving or fixing deliberately.

## Test/Build Signals

Compile coverage should verify that ISP lifecycle code can see the init/cleanup prototypes. Runtime signals include successful histogram stat node initialization, correct bin-shift behavior for 10-bit input, and cleanup releasing any DMA channel allocated by `isphist.c`.

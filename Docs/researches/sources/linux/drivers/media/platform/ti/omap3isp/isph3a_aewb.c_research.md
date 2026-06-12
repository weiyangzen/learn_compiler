# Research: sources/linux/drivers/media/platform/ti/omap3isp/isph3a_aewb.c

## Purpose

`isph3a_aewb.c` implements the H3A auto-exposure/auto-white-balance statistics engine. It validates userspace AEWB window configuration, calculates required statistics buffer sizes, stages register updates for safe application through `ispstat`, enables/disables the AEWB subclock and H3A PCR bit, exposes private V4L2 ioctls, and registers the AEWB statistics subdevice.

## Important APIs/Data Structures

- `h3a_aewb_ops` supplies `validate_params`, `set_params`, `setup_regs`, `enable`, and `busy` callbacks to the common `ispstat` layer.
- `struct omap3isp_h3a_aewb_config` is the userspace/private configuration object stored in `ispstat.priv`.
- `h3a_aewb_get_buf_size()` computes packet storage from window counts plus unsaturated block counters.
- `h3a_aewb_ioctl()` handles `VIDIOC_OMAP3ISP_AEWB_CFG`, `VIDIOC_OMAP3ISP_STAT_REQ`, `VIDIOC_OMAP3ISP_STAT_REQ_TIME32`, and `VIDIOC_OMAP3ISP_STAT_EN`.
- Public lifecycle functions are `omap3isp_h3a_aewb_init()` and `omap3isp_h3a_aewb_cleanup()`.

## Control Flow

Initialization allocates active and recovery AEWB configs, fills recovery defaults with minimum valid window geometry and maximum saturation, validates the recovery config, stores it in `recover_priv`, and calls `omap3isp_stat_init()` with AEWB subdev ops. Userspace config requests flow through `omap3isp_stat_config()`, which calls this file's validate/set callbacks. Validation checks saturation, even window dimensions, counts, starts, black-window dimensions, subsample increments, and buffer size bounds. Set-params compares each current field to the new config, marks `inc_config` and `update` when anything changes, and stores the computed buffer size.

During hardware setup, `h3a_aewb_setup_regs()` writes the active DMA buffer address, exits if no update is pending, composes PCR/window/start/black/subwindow register values, writes H3A registers, updates PCR AEW fields without touching unrelated bits, advances the config counter, clears update state, and records buffer size. Enable/disable toggles the AEW PCR bit and AEWB subclock. Busy reads the AEWB busy bit from H3A PCR.

## Dependencies

This file depends on `isp.h` for register and subclock helpers, `isph3a.h` for AEWB/H3A constants and prototypes, `ispstat.h` for the shared statistics framework, Linux slab allocation, and V4L2 event/ioctl support.

## Integration Points

AEWB is a statistics-only subdevice under the ISP's `isp_aewb` state. It shares the H3A hardware PCR register with AF, shares buffer/request/event logic with `ispstat`, and emits `V4L2_EVENT_OMAP3ISP_AEWB`. Register programming is synchronized by the `ispstat` state machine rather than direct media pad streaming.

## Risks

AEWB geometry requires even sizes and increments; invalid userspace inputs are rejected but off-by-one register composition remains sensitive. Because AF and AEWB share H3A PCR, incorrect mask changes could affect AF. The source snapshot shows an extra-looking brace in `h3a_aewb_set_params()` near black-window handling; if present in the actual build unit, compilation should fail, and if it is an artifact, the logic still deserves review. Buffer-size adjustment mutates the user config object, so callers must expect corrected sizes.

## Test/Build Signals

Build signals include successful compilation with H3A PCR bit definitions and UAPI config limits. Runtime signals include `omap3isp_stat_init()` creating the "AEWB" stat node, valid recovery configuration, successful AEWB config ioctl, buffer sizes large enough for requested windows, AEWB events/stat requests returning expected payload sizes, and subclock/PCR enable toggling without AF interference.

# Research: sources/linux/drivers/media/i2c/adv748x/adv748x-hdmi.c

## Purpose
`adv748x-hdmi.c` implements the ADV748x HDMI receiver and component processor subdevice. It detects HDMI signal/timings, programs supported DV timings, exposes EDID storage, reports RGB888 source format, controls picture adjustments and test patterns, and streams through the linked CSI-2 transmitter.

## Important APIs/data structures
`struct adv748x_hdmi` from `adv748x.h` owns the HDMI subdev, two media pads, control handler, current format/timings/aspect ratio, selected CSI-2 TX, and EDID cache. `adv748x_hdmi_timings_cap` bounds supported BT timings from 640x480 to 1920x1200 and 13 MHz to 162 MHz pixel clock. `adv748x_hdmi_video_standards[]` maps known CEA/DMT timings to hardware `vid_std` and vertical-frequency fields.

Subdev pad ops cover format, EDID, set/get/query DV timings, timing capabilities, and timing enumeration. Video ops cover input status and stream enable. Controls include brightness, contrast, saturation, hue, and HDMI CP test pattern.

## Control flow
Initialization sets default 1280x720p30 timings, sets a default 16:9 aspect ratio, initializes the subdev as `MEDIA_ENT_F_IO_DTV`, creates sink/source pads, and initializes controls. HDMI registration into the media device is triggered from the TXA CSI-2 registered path when HDMI is enabled in the device tree.

`query_dv_timings()` returns programmed timings when the CP pattern generator is enabled; otherwise it checks signal lock, reads TMDS pixel clock and timing registers, fills BT timing fields, handles interlaced second-field timing, fills optional standard metadata, and caches the result. `s_dv_timings()` validates requested timings against caps and known standards, programs video standard/frequency and DE horizontal adjustment, stores the timings, and updates interlace bits.

EDID `set_edid()` accepts up to four 128-byte blocks, writes them to the EDID register page in SMBus block chunks, updates repeater EDID size/control registers, and computes aspect ratio from the EDID. Setting zero blocks disables EDID and resets aspect ratio.

## Dependencies
This file depends on shared ADV748x register macros and state, V4L2 DV timings helpers, media formats, V4L2 controls, and the CSI-2 pixel-rate helper. Hardware initialization of HDMI/CP pages is performed by `adv748x-core.c`.

## Integration points
The HDMI subdevice is enabled by a device-tree endpoint on port `ADV748X_PORT_HDMI` and links to TXA only. It provides RGB888 to the CSI-2 bridge and propagates pixel clock into the TX pixel-rate control. User space interacts through subdev timing and EDID ioctls.

## Risks
Only timings listed in `adv748x_hdmi_video_standards[]` can be programmed even though the capability range is broader. Interrupt handling for cable/timing changes is explicitly not implemented, so cached timings update only through query paths. EDID is limited to four blocks here despite the cache size. Signal detection depends on VERT_FILTER and DE_REGEN bits, which may not capture every failure mode.

## Test/build signals
Build with ADV748x enabled. Runtime validation should cover timing enumeration, `s_dv_timings()` for each supported CEA/DMT mode, `query_dv_timings()` with live HDMI input and pattern generator enabled, EDID set/get/disable, source format reporting, pixel-rate propagation, and streaming through TXA.

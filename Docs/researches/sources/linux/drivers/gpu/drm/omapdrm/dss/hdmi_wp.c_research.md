# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi_wp.c

## Purpose
This file implements the HDMI wrapper register interface shared by HDMI versions. It controls wrapper IRQs, PHY/PLL power state commands, video start/stop, wrapper timing/format/interface programming, audio FIFO/DMA controls, resource mapping, and audio DMA address calculation.

## Important APIs/Data Structures
Public APIs include `hdmi_wp_dump()`, IRQ get/set/enable/clear helpers, `hdmi_wp_set_phy_pwr()`, `hdmi_wp_set_pll_pwr()`, `hdmi_wp_video_start()`, `hdmi_wp_video_stop()`, video timing/format/interface helpers, `hdmi_wp_init_vid_fmt_timings()`, audio DMA/format/enable/core-request helpers, `hdmi_wp_init()`, and `hdmi_wp_get_audio_dma_addr()`. Data passed through these APIs includes `struct hdmi_wp_data`, `struct hdmi_video_format`, `struct videomode`, `struct hdmi_config`, `struct hdmi_audio_format`, and `struct hdmi_audio_dma`.

## Control Flow
Power helpers write command fields in `HDMI_WP_PWR_CTRL` and poll status fields with `hdmi_wait_for_bit_change()`. Video configuration derives wrapper timings from `hdmi_config`, halves vertical fields for interlace, doubles horizontal fields for double-clock modes, writes timing registers, sets polarity/inversion bits, and starts video by setting bit 31 of `HDMI_WP_VIDEO_CFG`. Video stop clears frame-done status, disables video, and polls raw frame-done for up to roughly one second. Audio helpers program FIFO/DMA parameters and set enable/core-request bits.

## Dependencies
The file depends on `hdmi.h` register offsets/helpers, `omapdss.h`, `dss.h`, platform resource APIs, and `seq_file`. It is used by HDMI4/HDMI5 top-level and core files.

## Integration Points
HDMI top-level drivers use wrapper power and IRQ functions for hotplug and PLL/PHY sequencing. HDMI core configure functions call wrapper timing/format/interface helpers before programming core frame composer state. HDMI audio code configures wrapper DMA/FIFO and exposes the audio data register physical address to the `omap-hdmi-audio` platform device.

## Risks
The HSW timing offset differs for OMAP4 versus OMAP5 ES2+/DRA7, so wrapper version must be correct. `hdmi_wp_video_stop()` has a fixed polling loop and only logs failure. Power state polling failures return timeouts and must be unwound by callers. Audio register fields differ partly by wrapper version, especially OMAP4 channel masks.

## Test/Build Signals
Build signals are successful HDMI wrapper users compiling. Runtime signals include correct IRQ ack/enable behavior, PHY/PLL power status transitions, clean frame-done when disabling video, correct timing on interlaced/double-clock modes, and working HDMI audio DMA.

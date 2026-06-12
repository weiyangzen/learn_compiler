# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi_wp.c

## Purpose
This file implements the HDMI wrapper programming layer. The wrapper owns top-level HDMI IRQ status/enable, PHY and PLL power commands, video timing/format/interface registers, video start/stop, audio DMA/FIFO format/control registers, register dumping, resource mapping, and the audio DMA physical address.

## Important APIs/data structures
Public APIs include `hdmi_wp_dump()`, IRQ helpers, `hdmi_wp_set_phy_pwr()`, `hdmi_wp_set_pll_pwr()`, `hdmi_wp_video_start()`, `hdmi_wp_video_stop()`, video config helpers, `hdmi_wp_init_vid_fmt_timings()`, audio config helpers, `hdmi_wp_audio_enable()`, `hdmi_wp_audio_core_req_enable()`, `hdmi_wp_init()`, and `hdmi_wp_get_audio_dma_addr()`. Important data structures are `struct hdmi_wp_data`, `struct hdmi_video_format`, `struct omap_video_timings`, `struct hdmi_config`, `struct hdmi_audio_format`, and `struct hdmi_audio_dma`.

## Control flow
`hdmi_wp_init()` gets the `"wp"` memory resource, stores its physical base, and maps it. Power helpers write command fields in `HDMI_WP_PWR_CTRL` and poll status fields with `hdmi_wait_for_bit_change()`. Video configuration writes size, packing mode, sync polarities, interlace, master mode, and horizontal/vertical timing registers. Video start sets the enable bit; stop clears frame-done status, disables video, then polls raw frame-done for up to roughly one second. Audio helpers write FIFO format, DMA transfer/block sizes, transfer mode, threshold, audio enable, and core request bits.

## Dependencies
The file depends on `dss.h`, `hdmi.h`, Linux platform resources/I/O, and OMAP DSS version checks. It is used by both OMAP4 and OMAP5 HDMI core/platform code.

## Integration points
HDMI platform drivers initialize WP before PLL/PHY/core. HDMI core libraries use WP helpers while configuring video and audio. IRQ helpers are used by the top-level HDMI interrupt handler. The OMAP HDMI audio platform device receives the DMA address returned by `hdmi_wp_get_audio_dma_addr()`.

## Risks
Power-state polling assumes wrapper status fields update reliably; timeout handling is critical for hotplug and display enable. `hdmi_wp_video_stop()` logs but does not return an error if frame-done never arrives. OMAP4-specific audio channel fields are written only for certain DSS versions, so behavior differs by SoC. Timing conversion halves `y_res` for interlace, and mismatched caller assumptions can distort output.

## Test/build signals
Build requires HDMI wrapper register macros and shared HDMI structs. Runtime signals include successful `"wp"` ioremap, correct IRQ ack/enable behavior, PLL/PHY power status transitions, video frame-done on stop, valid display timing output, and audio DMA playback. Logs include WP mem resource/ioremap failures, PHY/PLL power mode timeouts, and missing frame-done on disable.

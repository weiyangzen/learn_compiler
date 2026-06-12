# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi4_core.c

## Purpose
This file implements the OMAP4-generation HDMI core programming library. It handles DDC/EDID reads, core video setup, AVI infoframe emission, audio clock recovery, I2S/audio FIFO setup through the HDMI wrapper, and register dumping for debugfs. It is not a full platform driver; it is called by the HDMI output driver after wrapper, PLL, PHY, regulator, and runtime PM setup.

## Important APIs/data structures
Public entry points are `hdmi4_read_edid()`, `hdmi4_configure()`, `hdmi4_core_dump()`, `hdmi4_core_init()`, `hdmi4_audio_config()`, `hdmi4_audio_start()`, and `hdmi4_audio_stop()`. The key data structures are `struct hdmi_core_data`, `struct hdmi_wp_data`, `struct hdmi_config`, `struct hdmi_core_video_config`, `struct hdmi_core_packet_enable_repeat`, `struct hdmi_core_audio_config`, `struct hdmi_audio_format`, and `struct hdmi_audio_dma`. Register access is through `hdmi_read_reg()`, `hdmi_write_reg()`, `REG_FLD_MOD()`, `REG_GET()`, and `FLD_MOD()`.

## Control flow
`hdmi4_core_init()` maps the `"core"` register resource. `hdmi4_read_edid()` initializes DDC, reads the base EDID block, and optionally reads the first extension block if the caller provided room and EDID byte `0x7e` reports one. DDC flow aborts any in-progress transaction, clocks SCL, clears FIFO, programs segment/slave/offset/count registers, polls status, drains 128 bytes from the FIFO, and validates checksum.

`hdmi4_configure()` prepares wrapper timing/format/interface registers, asserts HDMI core software reset, disables core powerdown, programs bus width, dither/truncation, HDMI/DVI mode, packet mode, and TMDS clock multiplier, then releases reset. In HDMI mode it packs and writes an AVI infoframe and enables repeated AVI/audio packets. `hdmi4_audio_config()` validates IEC/CEA audio descriptors, derives sample rate and channel count, computes ACR `N`/`CTS`, selects software or hardware CTS mode based on DSS features, configures wrapper DMA/FIFO format, writes HDMI core ACR/I2S/channel-status registers, and writes the CEA audio infoframe. Audio start/stop toggles the core audio enable bit and the wrapper core request bit.

## Dependencies
The file depends on `hdmi4_core.h`, `hdmi.h`, and `dss_features.h`, plus Linux I/O, delay, seq_file, and ALSA IEC958/CEA definitions. It calls shared helpers from `hdmi_common.c` and `hdmi_wp.c`: `hdmi_compute_acr()`, `hdmi_wp_init_vid_fmt_timings()`, `hdmi_wp_video_config_*()`, `hdmi_wp_audio_config_*()`, and `hdmi_wp_audio_core_req_enable()`. It relies on DSS feature flags such as `FEAT_HDMI_CTS_SWMODE` and `FEAT_HDMI_AUDIO_USE_MCLK`.

## Integration points
The OMAP4 HDMI platform code uses these functions after WP/PLL/PHY/core resources are initialized. EDID reads integrate with display connector operations. Video setup integrates with `hdmi_wp.c`, which owns wrapper timing and video start/stop. Audio setup integrates with the OMAP HDMI audio platform device through `struct omap_dss_audio` and wrapper DMA register programming. `hdmi4_core_dump()` contributes to HDMI debugfs register dumps.

## Risks
DDC access is polling based and has fixed timeouts; stuck buses, FIFO behavior changes, or missing checksum handling can break EDID reads. Only the first EDID extension block is read. Audio channel mapping is hard-coded and includes a TODO about HDMI speaker order. `hdmi_core_audio_infoframe_cfg()` mutates `info_aud->db4_ca` for multichannel audio. ACR calculation assumes the shared deep-color placeholder. Register field constants are hardware-specific, so small bitfield regressions can disable video or audio.

## Test/build signals
Build coverage requires the OMAP2 DSS HDMI code and ALSA headers. Runtime signals include successful `"core"` ioremap, valid EDID length/checksum, debugfs dump readability, visible HDMI/DVI output after `hdmi4_configure()`, and audio playback after `hdmi4_audio_config()` plus start. Error logs include DDC timeout/no-ack/bus-low messages and audio config `-EINVAL` for unsupported IEC sample rates or channel counts.

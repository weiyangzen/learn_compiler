# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi4_core.c

## Purpose

`hdmi4_core.c` programs the OMAP4 HDMI core block. It handles DDC/EDID transactions, core reset and video packet configuration, AVI infoframe writing, debug register dumps, audio clock/I2S/infoframe configuration, audio start/stop, and SoC-specific HDMI4 audio feature selection.

## Important APIs/Data Structures

- `hdmi_av_base()` derives the audio/video register window at offset `HDMI_CORE_AV`.
- `hdmi4_core_ddc_init()` and `hdmi4_core_ddc_read()` implement DDC setup and custom EDID block reads.
- `hdmi4_configure()` programs wrapper video timing/format/interface and core video/AVI packet state for HDMI or DVI mode.
- `hdmi4_core_dump()` emits a broad core and AV register dump through `seq_file`.
- `hdmi4_audio_config()`, `hdmi4_audio_start()`, and `hdmi4_audio_stop()` configure and control audio packets, I2S input, DMA wrapper format, and core request state.
- `struct hdmi4_features` and `hdmi4_soc_devices` select CTS software mode and MCLK use for OMAP4430 ES1/ES2 and later OMAP4 variants.

## Control Flow

- EDID reads begin with `hdmi4_core_ddc_init()`, which powers DDC clocks, aborts in-progress transactions, clocks SCL devices, and clears the FIFO. `hdmi4_core_ddc_read()` waits for readiness, programs segment/slave/offset/count, starts a read command, checks bus-low/no-ack, and reads bytes from the DDC FIFO.
- Video configuration initializes default core video settings, derives wrapper video timing via `hdmi_wp_init_vid_fmt_timings()`, configures wrapper timing/format/interface, asserts core software reset, writes core video mode, releases reset, writes AVI infoframe for HDMI mode, and enables repeated AVI/audio packets as needed.
- Audio configuration validates IEC/CEA inputs, derives word length/sample frequency/channel count, computes ACR `n`/`cts`, selects hardware vs software CTS behavior, configures DMA/FIFO format in the wrapper, writes core ACR/I2S/channel-status/audio-mode registers, and writes a CEA-861 audio infoframe.
- `hdmi4_core_init()` matches SoC features, records audio behavior flags in `struct hdmi_core_data`, and maps the `core` MMIO resource.

## Dependencies

- Linux IO, delay, platform, seq_file, SoC matching, ALSA IEC958/CEA audio definitions, and HDMI infoframe helpers.
- Local HDMI4 core register definitions from `hdmi4_core.h`.
- Common HDMI structures and register helpers through headers included by `hdmi4_core.h`.
- Wrapper helper functions from `hdmi.h` for video timing/format and audio DMA/FIFO programming.

## Integration Points

- `hdmi4.c` calls `hdmi4_core_init()` during probe, `hdmi4_configure()` during full display power-on, DDC helpers during bridge EDID reads, debug dump during HDMI debugfs reads, and audio helpers from display/audio callbacks.
- CEC code shares the same `struct hdmi_core_data` and core register base but is implemented in `hdmi4_cec.c`.
- The OMAP HDMI audio child driver passes `struct omap_dss_audio` to `hdmi4_audio_config()` indirectly through `hdmi4.c`.

## Risks

- DDC read logic uses fixed polling loops and assumes one-byte FIFO reads remain in progress until all requested bytes are consumed.
- `hdmi_core_write_avi_infoframe()` does not check the return value of `hdmi_avi_infoframe_pack()`.
- Audio configuration mutates `audio->cea->db1_ct_cc`/`db4_ca` for multichannel hardware requirements, which can surprise callers that reuse the structure.
- Channel mapping is hardcoded and marked TODO, so nonstandard layouts may be incorrect.
- SoC feature matching returns `-ENODEV` if no OMAP4 SoC match is found, making probe dependent on SoC device metadata.

## Test/Build Signals

- Build coverage requires the HDMI4 core source through the OMAP4 HDMI configuration.
- Runtime signals include successful core MMIO mapping, EDID reads through DDC, correct HDMI vs DVI video output, valid AVI infoframes, audio playback at supported sample rates/channel counts, and debugfs register dump access.
- Hardware tests should include OMAP4430 ES1/ES2 feature differences, no-ACK/bus-low EDID failures, 16-bit and 24-bit audio samples, stereo and multichannel audio, and suspend/resume around active audio/video.

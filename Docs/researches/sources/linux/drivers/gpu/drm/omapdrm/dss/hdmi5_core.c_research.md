# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi5_core.c

## Purpose
This file implements the OMAP5 HDMI core programming library: DDC/I2C master setup and EDID block reads, core register dumping, video timing/frame-composer setup, packetizer/sampler configuration, AVI infoframe and CSC range programming, interrupt masking, and HDMI audio core configuration.

## Important APIs/Data Structures
Public APIs are `hdmi5_core_ddc_init()`, `hdmi5_core_ddc_read()`, `hdmi5_core_ddc_uninit()`, `hdmi5_core_dump()`, `hdmi5_configure()`, `hdmi5_audio_config()`, and `hdmi5_core_init()`. Internal structures include `struct hdmi_core_vid_config`, `struct csc_table`, `struct hdmi_core_audio_config`, wrapper-facing `struct hdmi_video_format`, `struct hdmi_audio_format`, and `struct hdmi_audio_dma`. The code uses `struct hdmi_config`, `struct hdmi_avi_infoframe`, `struct omap_dss_audio`, IEC60958 status bytes, and CEA-861 audio infoframes.

## Control Flow
DDC initialization resets the I2C master, computes standard/fast SCL counters from a hard-coded 266 MHz interface clock, programs EDID slave/segment addresses, and unmasks done/error signals. DDC reads set the segment pointer, then poll each byte until I2CM done or error. `hdmi5_configure()` masks and clears interrupts, chooses full or limited quantization range, derives adjusted timing for interlace/double-clock modes, configures wrapper timings and format, programs CSC, frame composer timings, packetizer, sampler, optional AVI infoframe, video preambles, and unmutes interrupts. `hdmi5_audio_config()` validates LPCM 16-bit audio, maps sample frequency to ACR N/CTS through `hdmi_compute_acr()`, chooses 2/6/8-channel layout from the CEA infoframe, configures wrapper DMA/FIFO format, programs core audio registers, and writes the audio infoframe.

## Dependencies
It depends on `hdmi5_core.h` for register offsets and structs, `hdmi.h` for shared register helpers and HDMI types, DRM HDMI infoframe helpers, EDID constants, ALSA IEC958/CEA audio definitions, and wrapper functions implemented in `hdmi_wp.c`. It assumes runtime PM and power sequencing are handled by the caller.

## Integration Points
The top-level HDMI5 bridge calls `hdmi5_configure()` during display enable and `hdmi5_audio_config()` from audio callbacks or audio restore. DRM EDID probing calls `hdmi5_core_ddc_read()` through `drm_edid_read_custom()`. Debugfs uses `hdmi5_core_dump()` as part of the HDMI register dump. `hdmi5_core_init()` maps the `core` resource provided by the HDMI platform device.

## Risks
DDC uses polling rather than interrupts and can spend up to 1000 sleep iterations per byte. The SFR clock is hard-coded, so clock-tree changes would require review. Audio only accepts 16-bit word length and supported IEC958 sample rates. Quantization range is inferred from HDMI/DVI mode and AVI VIC, with all CEA modes except VIC 1 limited. Interlace and double-clock transformations must match wrapper and DISPC timing expectations. Manual register bitfield writes are dense and easy to regress.

## Test/Build Signals
Build signals include successful linkage with DRM HDMI infoframe and ALSA IEC958 definitions. Runtime signals include successful EDID reads, correct HDMI vs DVI output, proper limited/full RGB behavior, valid AVI/audio infoframes on HDMI sinks, working 32/44.1/48/88.2/96/176.4/192 kHz audio setup when 16-bit LPCM is used, and useful HDMI core debugfs register dumps.

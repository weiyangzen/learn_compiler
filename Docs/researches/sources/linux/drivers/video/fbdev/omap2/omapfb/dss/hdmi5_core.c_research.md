# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi5_core.c

## Purpose
This file implements the OMAP5 HDMI core programming library. It handles the OMAP5/DRA7 HDMI I2C master for EDID, frame composer timing, AVI infoframe fields, CSC and packetizer setup, interrupt masking/unmasking, audio clock/status/channel configuration, wrapper audio DMA/FIFO setup, and core register mapping.

## Important APIs/data structures
Public APIs are `hdmi5_read_edid()`, `hdmi5_core_dump()`, `hdmi5_configure()`, `hdmi5_audio_config()`, and `hdmi5_core_init()`. Important structures are `struct hdmi_core_data`, `struct hdmi_wp_data`, `struct hdmi_config`, `struct hdmi_core_vid_config`, `struct csc_table`, `struct hdmi_core_audio_config`, `struct hdmi_audio_format`, `struct hdmi_audio_dma`, and `struct omap_dss_audio`. The `csc_table_deepcolor` array provides coefficients for 24/30/36-bit and full-range variants, although current video setup uses limited 24-bit.

## Control flow
`hdmi5_core_init()` maps the `"core"` resource. `hdmi5_read_edid()` initializes I2CM timing, reads the base block, clamps extension reads to caller buffer capacity, reads each block byte-by-byte through the HDMI I2C master, then masks I2C interrupts. `hdmi5_configure()` masks all core interrupts, derives frame-composer timings from `struct hdmi_config`, configures WP timing/format/interface, writes limited-range CSC coefficients, forces AVI quantization range to limited, programs frame composer registers, packetizer, CSC scale, sampler mapping, optional AVI infoframe registers, video preambles and clocks, then unmutes interrupts.

`hdmi5_audio_config()` validates IEC/CEA descriptors, currently rejects non-16-bit samples, computes ACR, chooses 2/6/8-channel layout, configures WP DMA and FIFO format, writes core audio N/CTS/channel status/GPA/validity registers, unmutes audio, and writes the CEA audio infoframe fields.

## Dependencies
The file depends on `hdmi5_core.h`, `hdmi.h`, DRM EDID constants, ALSA IEC958/CEA audio definitions, and wrapper/audio helpers from `hdmi_wp.c`. It calls `hdmi_compute_acr()` from `hdmi_common.c` and shared register access/wait macros from the HDMI layer.

## Integration points
`hdmi5.c` calls this library during full HDMI enable, EDID reads, debugfs dumps, and audio config. WP timing and audio registers are configured alongside core registers. `hdmi5_configure()` mutates the cached `cfg->infoframe.quantization_range`, which affects later users of the same HDMI config. Core dump output is part of the top-level HDMI debugfs file.

## Risks
EDID reading is polling based and reads byte-by-byte with fixed retry counts; it does not validate EDID checksum locally. I2CM initialization uses a hard-coded 266 MHz DSS L3 ICLK assumption. Video support is limited to 24-bit RGB path and limited range. Audio only supports LPCM 16-bit samples and maps all non-2/non-6 layouts to 8-channel. Interrupt masking writes many fixed masks; changes to hardware interrupt layout could break DDC or audio. The audio infoframe uses field transformations specific to the core's swapped AUDICONF0 layout.

## Test/build signals
Build requires the OMAP5 HDMI core register definitions, DRM EDID header, and ALSA audio headers. Runtime signals include successful core ioremap, EDID reads for base and extension blocks, visible HDMI output after `hdmi5_configure()`, debugfs register dump output, and accepted 16-bit LPCM audio playback. Failures are logged for I2CM reset, I2C master errors, EDID timeouts, unsupported audio word lengths, and unsupported IEC sample rates.

# Research: sources/linux/sound/soc/meson/aiu.h

## Purpose
This header defines the shared AIU driver contract: AIU clock/interface structures, platform quirks, audio format mask, cross-file registration/probe declarations, exported DAI ops declarations, and AIU register offsets.

## Important APIs and Data Structures
`enum aiu_clk_ids` indexes `PCLK`, `AOCLK`, `MCLK`, and `MIXER` clock arrays. `struct aiu_interface` stores a clock bulk array, count, and IRQ. `struct aiu_platform_data` carries hardware capability flags. `struct aiu` stores SPDIF MCLK, I2S/SPDIF interface descriptors, and platform data.

Declared APIs include `aiu_of_xlate_dai_name()`, `aiu_hdmi_ctrl_register_component()`, `aiu_acodec_ctrl_register_component()`, FIFO DAI probe helpers, and exported DAI ops for AIU FIFO and encoder implementations. `AIU_FORMATS` defines the common PCM formats advertised by AIU DAIs.

## Control Flow
The header has no runtime control flow. It provides compile-time definitions consumed by the AIU core, FIFO, encoder, and codec-control files so those translation units can form one composite AIU module.

## Dependencies
The header forward-declares common clock, device, OF phandle, and ASoC types. It assumes ALSA PCM format macros are visible to including C files before `AIU_FORMATS` is used.

## Integration Points
All AIU files in this work item include this header directly or indirectly. Register offsets are used for regmap/component accesses in `aiu.c`, AIU FIFO files, encoder files, and codec-control files. The declarations allow `aiu.c` to bind DAI ops implemented in other files.

## Risks
Changing DAI ops declarations, structure fields, or clock id ordering affects several AIU files at once. Register offset mistakes break hardware programming across FIFO, encoder, and codec-control paths. `AIU_FORMATS` must remain compatible with the physical-width handling in FIFO and encoder code.

## Test and Build Signals
Build signals include all AIU composite objects compiling with matching declarations. Runtime signals include correct clock indexing, valid register accesses at declared offsets, advertised formats resolving to supported hardware modes, and successful cross-file registration of FIFO/encoder/control components.

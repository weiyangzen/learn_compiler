# Research: sources/linux/sound/soc/amd/vangogh/acp5x-i2s.c

## Purpose

`acp5x-i2s.c` provides the Vangogh ACP5x CPU DAI driver for SP and HS I2S/TDM interfaces. It programs sample resolution, TDM format, optional master clock generation, stream watermarks, ring sizes, and interface enable bits.

## Important APIs/Data Structures

- `DRV_NAME` is `acp5x_i2s_playcap`.
- `acp5x_i2s_set_fmt()` selects I2S versus DSP_A/TDM and clock-provider master/slave mode.
- `acp5x_i2s_set_tdm_slot()` encodes TDM slot count and slot width.
- `acp5x_i2s_hwparams()` maps sample format/rate to transfer resolution and, in master mode, clock divider values.
- `acp5x_i2s_trigger()` starts/stops the selected SP or HS stream and applies master clock generation through `acp5x_set_i2s_clk()`.
- `acp5x_i2s_dai` advertises two-channel playback/capture from 8 kHz to 96 kHz.

## Control Flow

Probe maps the I2S resource, defaults the DAI to master mode, and registers one legacy-named DAI. `hw_params` reads `struct acp5x_platform_info` from card driver data to choose SP or HS instance, programs sample length and optional TDM format, and computes BCLK/LRCLK dividers for supported 16-bit or 32-bit formats. Trigger start snapshots byte count, writes period watermark and buffer size for the selected direction/instance, programs master clock if enabled, sets the stream enable bit, and enables the interface interrupt. Trigger stop clears the stream bit and disables interface interrupts when both directions are idle.

## Dependencies

The file depends on `acp5x.h` for stream structures, constants, register names, MMIO helpers, byte-count helper, and clock helper. It uses ALSA SoC DAI and PCM APIs.

## Integration Points

`pci-acp5x.c` creates `acp5x_i2s_playcap` instances for SP and HS resources. `acp5x-pcm-dma.c` supplies the PCM component and stream-private state, while `acp5x-mach.c` supplies `acp5x_platform_info` and DAI format constraints.

## Risks

Master-mode divider calculation accepts only specific sample formats and rates; unsupported combinations fail `hw_params`. TDM and master-mode state is stored in `i2s_dev_data`, so concurrent links must agree on shared interface assumptions. Correct SP/HS selection depends on machine startup callbacks setting card driver data before hw_params.

## Test/Build Signals

Build signals include platform alias `acp5x_i2s_playcap` and the ACP5x DAI operations. Runtime signals include successful format/clock negotiation, SP/HS register selection matching the machine link, stream trigger toggling, and no invalid divider errors for expected 48 kHz stereo paths.

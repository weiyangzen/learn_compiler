# Research: sources/linux/sound/soc/amd/raven/acp3x-i2s.c

## Purpose

`acp3x-i2s.c` provides the Raven ACP3x CPU DAI driver for I2S/TDM playback and capture. It programs I2S or Bluetooth TDM format registers and controls stream enable/disable at DAI trigger time.

## Important APIs/Data Structures

- `DRV_NAME` is `acp3x_i2s_playcap`.
- `acp3x_i2s_set_fmt()` selects I2S versus DSP_A/TDM mode.
- `acp3x_i2s_set_tdm_slot()` builds the TDM frame format from slot count and slot width.
- `acp3x_i2s_hwparams()` selects transfer resolution and writes `ITER`/`IRER` sample length and optional format registers.
- `acp3x_i2s_trigger()` writes watermarks, ring sizes, stream enable bits, and interface interrupt enables.
- `acp3x_i2s_dai` advertises playback up to 96 kHz/8 channels and capture up to 48 kHz/2 channels.

## Control Flow

Probe maps the I2S register resource and registers one legacy-named DAI. During `hw_params`, the driver reads `struct acp3x_platform_info` from the ASoC card to choose SP or BT instance for the stream, maps PCM sample format to ACP resolution bits, and updates the proper transmit or receive register. Trigger start snapshots the byte counter, programs period watermark and buffer size, enables the selected stream bit, and enables the corresponding I2S/TDM interrupt block. Trigger stop clears the stream bit and disables interface interrupts when both directions for that block are idle.

## Dependencies

The file depends on `acp3x.h` for register offsets, helper MMIO accessors, stream state structures, constants, and byte-count helper. It uses ALSA SoC DAI operations and PCM runtime APIs.

## Integration Points

The Raven PCI parent creates multiple `acp3x_i2s_playcap` platform devices for SP and BT resources. Machine/card data supplies `acp3x_platform_info`, and `acp3x-pcm-dma.c` supplies the PCM component and stream-private DMA state used here.

## Risks

DAI register selection depends on card driver data being populated. TDM settings are global in `i2s_dev_data`, so simultaneous streams with different TDM format expectations would conflict. Stop-time interrupt disable checks both directions but only for the selected hardware block.

## Test/Build Signals

Build signals include platform alias `acp3x_i2s_playcap` and one DAI with legacy naming. Runtime signals include successful `set_fmt`, `hw_params`, and trigger calls, correct SP/BT instance selection from card data, and stream start/stop toggling the expected ACP I2S or BT TDM registers.

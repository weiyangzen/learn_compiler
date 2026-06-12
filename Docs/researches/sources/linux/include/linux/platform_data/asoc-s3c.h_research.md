# Research: sources/linux/include/linux/platform_data/asoc-s3c.h

## Purpose
Defines Samsung S3C/S3C64xx audio platform data for I2S, PCM, and AC97 pin and DMA setup.

## Important APIs/Data Structures
GPIO bank constants select AC97 pin banks. `struct samsung_i2s_type` holds I2S quirks and an IDMA address. `struct s3c_audio_pdata` contains a GPIO configuration callback, DMA filter and channel data pointers, secondary playback/capture pointers, and I2S type data.

## Control Flow
Machine initialization supplies platform data. Audio drivers call `cfg_gpio()` to mux pins, use DMA filter data to request channels, and adjust behavior based on I2S quirk bits.

## Dependencies
Includes `linux/dmaengine.h`; uses `struct platform_device`, `dma_filter_fn`, `dma_addr_t`, and `u32`.

## Integration Points
Bridges Samsung machine init, pin mux setup, DMAengine, ASoC CPU DAI drivers, and I2S feature quirks such as TDM or IDMA support.

## Risks
Incorrect quirk bits can enable unsupported paths or miss required reset handling. DMA pointer mismatches can route playback/capture to the wrong channel.

## Test/Build Signals
Build Samsung ASoC variants. Runtime tests should validate pin setup, DMA channel allocation, stereo/secondary DAI behavior, and TDM/IDMA modes where supported.

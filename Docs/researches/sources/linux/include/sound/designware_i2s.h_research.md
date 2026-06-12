# Research: sources/linux/include/sound/designware_i2s.h

## Purpose
This header defines platform configuration for the DesignWare I2S ALSA driver. It describes clock setup data, controller capabilities, quirks, DMA metadata, and maximum channel support constants.

## Important APIs/Data Structures
`struct i2s_clk_config_data` carries channel count, sample width, and sample rate for clock callbacks. `struct i2s_platform_data` exposes playback/record/master/slave capability flags, supported formats/rates, component-register quirks, DMA data pointers, DMA filter, clock configuration callback, and platform init callback. `struct i2s_dma_data` stores DMA address, burst, bus width, and filter data. Register offsets `I2S_RXDMA` and `I2S_TXDMA` name DMA registers.

## Control Flow
There is no executable code. Runtime flow is driven by the DesignWare I2S driver: read platform data, apply quirks, call optional platform init, configure clock via `i2s_clk_cfg`, and use DMA data/filter callbacks when opening playback or capture streams.

## Dependencies
The header includes `<linux/dmaengine.h>` and `<linux/types.h>`. It forward-declares `struct dw_i2s_dev` for the platform init hook and depends on ALSA SoC code using the format/rate bitmasks.

## Integration Points
Platform code or glue drivers populate `struct i2s_platform_data` to adapt the generic DesignWare I2S controller to SoC-specific clocks, DMA, quirks, and capabilities. DMAengine PCM setup consumes `struct i2s_dma_data`.

## Risks
Capability flags and quirk bits are plain macros nested in structs, so wrong combinations can advertise unsupported stream directions or sample formats. DMA address width, max burst, and register offsets must match hardware integration or playback/capture will underrun, overrun, or fail to start.

## Test/Build Signals
Build signal is successful DesignWare I2S platform compilation. Runtime signals include correct probe capability detection, clock callback values matching requested PCM params, DMA channel allocation, working playback/capture at advertised rates and widths, and no format/rate over-advertising in ALSA.

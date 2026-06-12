# Research: sources/linux/sound/soc/intel/keembay/kmb_platform.h

## Purpose

This header defines KeemBay I2S/TDM register offsets, bit fields, channel limits, DMA handshake registers, and private driver state used by `kmb_platform.c`.

## Important APIs and Data Structures

- Register macros cover common I2S control (`IER`, `IRER`, `ITER`, `CER`, `CCR`), per-channel FIFO/control/status registers, component parameter registers, PSS configuration, and DMA handshake registers.
- Field extraction macros decode component capabilities such as TX/RX enablement, channel count, FIFO depth, APB data width, and word size.
- `struct i2s_clk_config_data` stores channels, data width, and sample rate.
- `struct kmb_i2s_info` is the main per-device state object.

## Control Flow

The header has no direct control flow. Its macros are used by probe, hw_params, trigger, IRQ, and DMA/PIO helper paths to address hardware registers consistently.

## Dependencies

It depends on Linux bit/field helpers, type definitions, and `snd_dmaengine_dai_dma_data` from the ASoC dmaengine layer.

## Integration Points

`kmb_platform.c` consumes this header to program KeemBay DesignWare I2S registers and to pass DMA metadata to ASoC.

## Risks

Incorrect register offsets or field definitions can corrupt hardware programming. Channel constants and FIFO-depth decoding must match the KeemBay databook and the component parameter register layout.

## Test and Build Signals

Compilation of `kmb_platform.c` is the primary build signal. Runtime signals include correct FIFO threshold calculation from `I2S_COMP_PARAM_1`, valid register writes during stream start, and expected DMA handshake register behavior.

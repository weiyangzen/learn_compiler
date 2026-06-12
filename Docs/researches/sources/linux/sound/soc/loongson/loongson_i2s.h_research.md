# Research: sources/linux/sound/soc/loongson/loongson_i2s.h

## Purpose

This header defines Loongson I2S registers, control bits, DMA metadata structures, private state, and shared exported DAI/PM declarations.

## Important APIs and Data Structures

- Register macros define `LS_I2S_VER`, `CFG`, `CTRL`, RX/TX data addresses, `CFG1`, and PCI DMA order registers.
- Control bits cover MCLK/BCLK readiness, master mode, MSB mode, RX/TX enables, DMA enables, reset, and interrupts.
- `struct loongson_dma_data` describes custom PCI DMA device address, order register, and IRQ.
- `struct loongson_i2s` stores device, unioned generic/custom DMA data, regmap, MMIO base, revision, and clock state.
- Exports: `loongson_i2s_pm` and `loongson_i2s_dai`.

## Control Flow

The header has no direct logic. The shared DAI and bus-specific probes use these definitions for register programming and data exchange.

## Dependencies

It depends on regmap and ASoC dmaengine PCM definitions.

## Integration Points

It is included by common I2S code, PCI glue, platform glue, and custom DMA code to keep their shared state layout aligned.

## Risks

The unioned DMA fields mean platform and PCI users interpret the same storage differently; bus glue must register the matching PCM component. Register offsets differ between common and PCI-specific DMA order regions.

## Test and Build Signals

Successful builds of PCI and platform I2S drivers verify the shared definitions. Runtime signals are correct register offsets for stream data and order registers on each bus.

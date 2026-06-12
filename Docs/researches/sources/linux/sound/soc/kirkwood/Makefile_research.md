# Research: sources/linux/sound/soc/kirkwood/Makefile

## Purpose

This Makefile builds the Kirkwood/MVEBU ASoC core platform driver and the Armada 370 DB board driver based on Kconfig selections.

## Important APIs and Data Structures

- `snd-soc-kirkwood-y := kirkwood-dma.o kirkwood-i2s.o` combines the DMA component and CPU DAI driver.
- `snd-soc-armada-370-db-y := armada-370-db.o` defines the board object.
- `obj-$(CONFIG_SND_KIRKWOOD_SOC)` and `obj-$(CONFIG_SND_KIRKWOOD_SOC_ARMADA370_DB)` gate those objects.

## Control Flow

Kbuild evaluates the config symbols and emits the core and board objects independently.

## Dependencies

It depends on the matching Kconfig symbols and the listed C files.

## Integration Points

The core object exports/registers the platform component consumed by Kirkwood machine drivers, while the board object registers the Armada 370 DB card.

## Risks

Splitting DMA and I2S into one module means either source can break the core module link. The board driver depends on the core DAI/component being present at runtime.

## Test and Build Signals

Selected builds should compile `kirkwood-dma.o`, `kirkwood-i2s.o`, and, for the board option, `armada-370-db.o`.

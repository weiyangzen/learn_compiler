# Research: sources/linux/sound/soc/kirkwood/Kconfig

## Purpose

This Kconfig fragment declares Marvell Kirkwood/Dove/MVEBU audio controller support and the Armada 370 Development Board machine driver.

## Important APIs and Data Structures

- `SND_KIRKWOOD_SOC` enables the core Kirkwood audio platform/I2S driver.
- `SND_KIRKWOOD_SOC_ARMADA370_DB` enables the Armada 370 DB card driver and selects CS42L51 and S/PDIF codec support.

## Control Flow

The menu exposes the core driver first, then the board driver only when the core, MVEBU or compile-test, and I2C requirements are met.

## Dependencies

The core depends on `ARCH_DOVE || ARCH_MVEBU || COMPILE_TEST`. The board depends on `SND_KIRKWOOD_SOC`, `ARCH_MVEBU || COMPILE_TEST`, and `I2C`.

## Integration Points

These symbols drive the local Makefile to compile `kirkwood-dma.o`, `kirkwood-i2s.o`, and optionally `armada-370-db.o`.

## Risks

Board support without the selected codec dependencies would fail to bind the CS42L51 or S/PDIF paths. Core support must remain available for both OF and platform-data based systems.

## Test and Build Signals

Menu visibility and `make oldconfig` dependency resolution are the main signals. Enabled builds should produce `snd-soc-kirkwood` and optionally `snd-soc-armada-370-db`.

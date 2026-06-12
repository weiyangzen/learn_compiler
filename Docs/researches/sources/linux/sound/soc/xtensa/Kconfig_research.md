# Research: sources/linux/sound/soc/xtensa/Kconfig

## Purpose

`Kconfig` defines the Xtensa ASoC option for the XTFPGA I2S master controller. It allows platforms with codecs attached to the XTFPGA daughter-board I2S interface to build the controller driver.

## Important APIs/Data Structures

- `SND_SOC_XTFPGA_I2S` is a tristate option labeled `XTFPGA I2S master`.
- The option selects `REGMAP_MMIO`, which the driver uses for its MMIO register map.

## Control Flow

There is no runtime control flow. Selecting the option controls whether `xtfpga-i2s.o` is built through the local Makefile.

## Dependencies

The option appears under the Xtensa menu and depends on the surrounding ASoC configuration context. It selects regmap MMIO support but does not encode dependencies for clocks, runtime PM, platform resources, IRQs, or codec drivers.

## Integration Points

This file feeds `sound/soc/xtensa/Makefile`. The help text notes that other XTFPGA audio subsystem drivers and codec drivers are also required for a complete sound path.

## Risks

The Kconfig option can be enabled without a complete board/card configuration. Required runtime resources are validated only by the driver at probe.

## Test/Build Signals

Build validation includes `REGMAP_MMIO` selection and creation of `snd-soc-xtfpga-i2s` when enabled. Runtime validation requires a `cdns,xtfpga-i2s` device with MMIO, IRQ, and clock resources.

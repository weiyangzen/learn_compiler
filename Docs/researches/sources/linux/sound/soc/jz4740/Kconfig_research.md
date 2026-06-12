# Research: sources/linux/sound/soc/jz4740/Kconfig

## Purpose

This Kconfig fragment exposes the Ingenic JZ4740-family I2S ASoC driver option.

## Important APIs and Data Structures

- `config SND_JZ4740_SOC_I2S` is a tristate option named `SoC Audio (I2S protocol) for Ingenic JZ4740 SoC`.
- It selects `REGMAP_MMIO` and `SND_SOC_GENERIC_DMAENGINE_PCM`.

## Control Flow

Kconfig presents the option under the `JZ4740` menu and constrains selection to MIPS or compile-test builds with I/O memory support.

## Dependencies

The option depends on `MIPS || COMPILE_TEST` and `HAS_IOMEM`.

## Integration Points

When enabled, the corresponding Makefile builds the JZ4740 I2S platform driver and generic dmaengine PCM support is available for it.

## Risks

Missing dependency or select entries would cause compile errors around MMIO regmap or dmaengine PCM registration. Over-broad selection can build-test hardware code outside its normal architecture, which is intended here through `COMPILE_TEST`.

## Test and Build Signals

With `CONFIG_SND_JZ4740_SOC_I2S=y` or `m`, Kbuild should compile `jz4740-i2s.o`; menuconfig should show the option only when dependencies are satisfied.

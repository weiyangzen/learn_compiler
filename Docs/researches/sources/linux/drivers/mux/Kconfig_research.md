# Research: sources/linux/drivers/mux/Kconfig

## Purpose
This Kconfig file defines the Linux multiplexer subsystem options. It gates the generic mux core with `MUX_CORE`/`MULTIPLEXER` and exposes concrete mux controller drivers for Analog Devices I2C/SPI chips, GPIO-controlled muxes, and MMIO/regmap bitfield muxes.

## Important APIs/Data Structures
- `MULTIPLEXER` is an internal boolean selected by mux support.
- `MUX_CORE` enables the generic mux framework used by providers and consumers.
- `MUX_ADG792A`, `MUX_ADGS1408`, `MUX_GPIO`, and `MUX_MMIO` are tristate driver symbols with bus or firmware dependencies.

## Control Flow
There is no runtime control flow. The file controls which object files are built and which menu entries appear under "Multiplexer drivers" when `MULTIPLEXER` is enabled.

## Dependencies
- `MUX_ADG792A` depends on `I2C`.
- `MUX_ADGS1408` depends on `SPI`.
- `MUX_GPIO` depends on `GPIOLIB || COMPILE_TEST`.
- `MUX_MMIO` depends on `OF` and selects `REGMAP_MMIO`.

## Integration Points
The symbols in this file are consumed by `drivers/mux/Makefile`. Device-tree/platform descriptions select the concrete drivers indirectly by enabling these config symbols and matching compatible strings in the C drivers.

## Risks
The top-level `MULTIPLEXER` symbol is separate from user-visible `MUX_CORE`; enabling individual drivers without a coherent mux core selection would break build expectations if the Makefile or Kconfig dependency model changes. Driver help text also documents module names that must match Makefile object naming.

## Test/Build Signals
Build coverage comes from Kconfig dependency resolution and compiling the selected modules. `COMPILE_TEST` can exercise `MUX_GPIO` outside native GPIO hardware, while bus-specific options require I2C, SPI, OF, or regmap support to be present.

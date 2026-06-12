# Research: sources/linux/include/linux/mfd/lpc_ich.h

## Purpose
This header defines the small shared data contract for Intel LPC ICH-style southbridge MFD support. It describes GPIO resource indexes, GPIO register-layout variants, SPI controller type metadata, watchdog version metadata, and the software node used to instantiate the GPIO child.

## Important APIs/Data Structures
`ICH_RES_GPIO` and `ICH_RES_GPE0` identify GPIO and GPE0 resource slots. `enum lpc_gpio_versions` describes supported GPIO block variants, including I3100, ICH v5/v6/v7/v9/v10 corporate/consumer, and Avoton.

`struct lpc_ich_info` is the central per-chip descriptor. It stores a display name, iTCO watchdog version, GPIO version, Intel SPI type, optional GPIO info pointer, and a `use_gpio` flag. `lpc_ich_gpio_swnode` is exported as the software-node identity for the GPIO child.

## Control Flow
The LPC ICH parent driver selects a `struct lpc_ich_info` entry for the detected chipset, then uses the metadata to decide which child resources to create. GPIO setup is controlled by the `gpio_version`, `gpio_info`, resource indexes, and `use_gpio`; SPI setup is controlled by `spi_type`; watchdog setup uses `iTCO_version`.

## Dependencies
The header depends on `linux/platform_data/x86/spi-intel.h` for `enum intel_spi_type` and on Linux software-node support through the externally declared `lpc_ich_gpio_swnode`.

## Integration Points
It integrates the LPC/ICH MFD parent with Intel SPI, iTCO watchdog, GPIO, and platform resource code. The GPIO child uses the resource indexes and software node to bind to the right MMIO/GPE windows.

## Risks
The chip descriptor is compact but central; a wrong `gpio_version` or `spi_type` can bind a child to incompatible register semantics. `use_gpio` is an unsigned byte flag, so callers should treat it as boolean policy rather than a count. The forward-declared `lpc_ich_gpio_info` keeps layout private, which is useful for encapsulation but means mismatched declarations are caught only at consumer compile/link time.

## Test/Build Signals
Build signals include successful compilation of LPC ICH core, Intel SPI platform-data users, watchdog, and GPIO child code. Runtime signals include correct chipset name selection, expected child creation, valid GPIO/GPE resources, and no GPIO child on chipsets where `use_gpio` is disabled.

# Research: sources/linux/include/linux/mfd/axp20x.h

## Purpose
This header is the shared public interface for the X-Powers AXP PMIC family. It defines supported variants, per-variant register addresses, regulator IDs, IRQ IDs, the core `struct axp20x_dev`, a variable-width register read helper, and common match/probe/remove APIs.

## Important APIs/data structures
- `enum axp20x_variants` lists supported chips from AXP152 through AXP15060.
- Register constants cover power input/status, regulator outputs, charger/fuel gauge/ADC/GPIO/RTC-like data, IRQ enable/status banks, USB/BC detect, Type-C, and variant-specific control registers.
- Multiple regulator-ID enums define stable IDs per variant, each ending in `*_REG_ID_MAX`.
- Multiple IRQ enums define event numbers per variant, including explicit gaps and reordered PEK edge events for press handling semantics.
- `struct axp20x_dev` stores device, IRQ, regmap, regmap IRQ data/chip, variant, MFD cell table, and regmap config.
- `axp20x_read_variable_width()` reads adjacent registers to compose a 9-16 bit value.
- `axp20x_match_device()`, `axp20x_device_probe()`, and `axp20x_device_remove()` are the core lifecycle APIs.

## Control flow
Bus drivers create a regmap and `struct axp20x_dev`, call `axp20x_match_device()` to select variant-specific cells/regmap/IRQ chip data, then call `axp20x_device_probe()` to register children and IRQs. Child drivers consume variant register and regulator/IRQ IDs. The inline variable-width helper reads high then low bytes and returns either a negative error or composed value.

## Dependencies
The file includes `<linux/regmap.h>` and uses MFD cell, regmap IRQ, and device types. It depends heavily on regmap/regmap-irq, regulator, power-supply, GPIO, ADC/IIO, RTC/input/watchdog-like child subsystems depending on variant.

## Integration points
Regulator drivers use the variant regulator-ID enums and voltage/output registers. Power-supply and fuel-gauge code use ADC, coulomb counter, charger, and battery registers. Input drivers use PEK IRQ IDs. GPIO and ADC consumers use per-variant control/status registers. Core MFD code uses `cells`, `nr_cells`, and `regmap_irq_chip`.

## Risks
The header encodes many variant-specific layouts with overlapping names and addresses; using constants for the wrong variant can target unrelated hardware. IRQ enums contain intentional gaps and non-bit-order events, so code must not assume contiguous bit positions. `axp20x_read_variable_width()` shifts by `width - 8`; invalid widths below 8 would be unsafe, and callers must validate width externally.

## Test/build signals
Build all enabled AXP MFD, regulator, power-supply, GPIO, ADC, RTC, and input drivers. Runtime signals include successful variant matching, child registration with expected `nr_cells`, regmap IRQ mapping for variant events, regulator enumeration up to the correct `*_REG_ID_MAX`, and correct multi-byte ADC/fuel-gauge reads.

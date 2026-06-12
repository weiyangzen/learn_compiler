# Research: sources/linux/drivers/mfd/arizona-spi.c

## Purpose
Implements the SPI bus interface for Arizona codec MFD devices, including ACPI board quirks for x86 tablets. It creates a SPI regmap for supported variants and delegates common bring-up to `arizona_dev_init()`.

## Important APIs/Data Structures
- `arizona_spi_probe()` maps SPI/OF/ACPI match data to WM5102, WM5110/WM8280, WM1831/CS47L24 regmap configs.
- ACPI GPIO mappings provide reset and LDO-enable names for Windows-style firmware tables.
- Android ACPI handling obtains a reset GPIO and defers until board lookup tables exist.
- `arizona_micd_aosp_ranges[]` provides headset button impedance mappings for ACPI platforms.

## Control Flow
Probe selects a compiled-in regmap config, allocates state, initializes SPI regmap, fills type/device/IRQ, runs ACPI-specific setup if present, and calls the core initializer. ACPI setup may add GPIO lookup tables, enable a 32 kHz clock via ACPI method, force low-level IRQ trigger flags, and set mic-detect defaults. Removal calls `arizona_dev_exit()`.

## Dependencies
Depends on SPI, regmap SPI, ACPI, GPIO descriptor/machine lookup support, PM hooks, and Arizona core/variant symbols.

## Integration Points
This is the transport wrapper for SPI-connected Arizona codecs. ACPI quirk data feeds directly into `struct arizona_pdata`, which the core uses for reset, IRQ flags, mic-detect debounce/ranges, and headphone detection.

## Risks
ACPI tables for these devices are known to be incomplete or wrong; GPIO lookup and IRQ trigger corrections are essential. Missing compiled-in variant support rejects matched hardware. SPI match data must agree with the physical codec and selected regmap.

## Test/Build Signals
Build with SPI and selected Arizona variants. Runtime validation should include OF SPI probe, ACPI Windows/Android tablet probe, reset GPIO acquisition/defer behavior, IRQ trigger correction, and successful child creation by the core.

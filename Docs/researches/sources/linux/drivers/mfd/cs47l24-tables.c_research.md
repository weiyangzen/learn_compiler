# Research: sources/linux/drivers/mfd/cs47l24-tables.c

## Purpose
This file provides CS47L24-specific Arizona regmap data: a Rev A register patch, a full regmap IRQ description, default register values, readable/volatile register filters including ADSP memory ranges, and the exported SPI regmap configuration. It supplies static hardware-description data to the wider Arizona MFD stack.

## Important APIs and Data Structures
`cs47l24_reva_patch` is applied by `cs47l24_patch()` through `regmap_register_patch()`. `cs47l24_irqs` maps `ARIZONA_NUM_IRQ` logical IRQ IDs to status-register offsets and masks across six interrupt status registers. `cs47l24_irq` is the exported `regmap_irq_chip` with status, mask, and ack bases at the Arizona interrupt status registers.

`cs47l24_reg_default` is the large default table for the device's control registers. `cs47l24_is_adsp_memory()` identifies DSP2 and DSP3 PM/ZM/XM/YM memory ranges. `cs47l24_readable_register()` covers the CS47L24 control, audio, mixer, IRQ, DSP, ASRC, ISRC, GPIO, and pad-control register map, falling back to ADSP memory detection. `cs47l24_volatile_register()` marks reset/status/IRQ/DSP buffer/status and ADSP memory registers as volatile. `cs47l24_spi_regmap` exports a big-endian 32-bit-register, 16-bit-value SPI regmap with 16 pad bits, Maple cache, defaults, readable/volatile callbacks, and max register `0x3b3fff`.

## Control Flow
The only direct function flow is `cs47l24_patch()`, which registers the Rev A patch and returns the regmap result. IRQ behavior is declarative: the Arizona core can install `cs47l24_irq` to expose virtual IRQs for GPIOs, DSP RAM ready and DSP IRQ lines, speaker/headphone faults, clock/FLL events, write sequencer completion, boot done, and sample/ASRC/ISRC errors. Regmap invokes the readable and volatile callbacks during normal register access and cache decisions.

## Dependencies
The file depends on Linux module and device support, regmap through the included Arizona core headers, `<linux/mfd/arizona/core.h>`, `<linux/mfd/arizona/registers.h>`, and local `arizona.h`. It is transport-specific only to the extent that it exports a SPI regmap config; broader Arizona code owns device creation and runtime behavior.

## Integration Points
Arizona MFD/bus code uses `cs47l24_spi_regmap` to instantiate the CS47L24 register map and calls `cs47l24_patch()` during initialization. The exported `cs47l24_irq` integrates with regmap IRQ handling for child drivers needing codec, GPIO, DSP, clock, or fault interrupts. Codec and DSP children depend on the readable/volatile maps to access mixer controls and DSP2/DSP3 memories.

## Risks
The IRQ table must remain aligned with `ARIZONA_NUM_IRQ` and the Arizona IRQ enum indices; an incorrect offset or mask would route interrupts incorrectly. Register defaults and access predicates are large and easy to desynchronize from hardware definitions. ADSP memory is treated as readable and volatile, which is safe for freshness but bypasses useful caching. The file exports only a SPI regmap config; any I2C support would require a matching configuration elsewhere.

## Test/Build Signals
Build signals include successful export of `cs47l24_patch`, `cs47l24_irq`, and `cs47l24_spi_regmap`. Runtime signals include successful patch registration, regmap IRQ chip setup across six status registers, correct virtual IRQ behavior for DSP/clock/fault events, valid SPI big-endian register access, stable cache behavior for defaults, and successful reads/writes to DSP2/DSP3 memory ranges used by firmware or DSP clients.

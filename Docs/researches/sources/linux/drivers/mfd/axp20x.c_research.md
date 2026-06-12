# Research: sources/linux/drivers/mfd/axp20x.c

## Purpose
Provides the bus-independent MFD core for X-Powers AXP PMIC families. It defines variant-specific regmap access rules, IRQ chips, child-cell layouts, power-off handling, and common probe/remove functions used by I2C and RSB transports.

## Important APIs/Data Structures
- Regmap access tables/configs describe writable and volatile ranges for AXP152, AXP192, AXP20x, AXP22x, AXP288/803/813, AXP313A/323, AXP717, AXP806, and AXP15060.
- `regmap_irq` arrays and `regmap_irq_chip` structures map PMIC interrupt registers to Linux IRQ domains.
- Variant `mfd_cell` arrays register regulators, PEK, GPIO, ADC, battery, AC/USB power-supply, charger, extcon, fuel-gauge, and ACPI helper children.
- `axp20x_match_device()` selects the variant configuration and adjusts cell layout when no IRQ exists.
- `axp20x_device_probe()` handles AXP806 bus mode, regmap IRQ chip setup, child registration, and power-off handler registration.

## Control Flow
Bus glue sets device, IRQ, and regmap, then calls `axp20x_match_device()` and `axp20x_device_probe()`. The matcher uses firmware match data to choose regmap config, IRQ chip, child table, and special flags. Probe programs AXP806 address-extension mode when needed, creates a regmap IRQ chip if an IRQ line exists, registers selected children, and registers a power-off handler for all but AXP288. Removal removes children and the regmap IRQ chip.

## Dependencies
Depends on regmap/regmap-irq, MFD core, OF/ACPI device properties, reboot/sys-off registration, and public AXP20x register definitions.

## Integration Points
`axp20x-i2c.c` and `axp20x-rsb.c` provide transports. Child drivers consume named IRQ resources and the shared parent regmap. `axp20x_power_off()` integrates non-AXP288 variants with system shutdown.

## Risks
The variant matrix is large; wrong cell, IRQ, or access-table selection breaks only certain chips. No-IRQ boards intentionally fall back to regulator-only cells unless a variant has a safer no-IRQ table. AXP806 master/slave mode register programming must match board wiring.

## Test/Build Signals
Build both bus glue drivers and relevant child drivers. Runtime validation should cover variant logs, no-IRQ regulator-only fallback, IRQ resource delivery, AXP806 master/slave DT properties, power-off behavior, and probe/remove cleanup.

# Research: sources/linux/drivers/mfd/axp20x-rsb.c

## Purpose
Implements the Sunxi RSB transport driver for selected X-Powers AXP PMICs. It mirrors the I2C glue but initializes a regmap over the RSB bus and delegates to the common AXP20x core.

## Important APIs/Data Structures
- `axp20x_rsb_probe()` allocates `struct axp20x_dev`, assigns device/IRQ, matches the variant, creates an RSB regmap, and calls common probe.
- `axp20x_rsb_remove()` delegates removal to `axp20x_device_remove()`.
- OF match table covers AXP223, AXP717, AXP803, AXP806, AXP809, and AXP813.

## Control Flow
When a Sunxi RSB device matches a supported compatible, probe prepares parent state and variant-specific regmap configuration through `axp20x_match_device()`, initializes the regmap with `devm_regmap_init_sunxi_rsb()`, and enters `axp20x_device_probe()`. Removal obtains device data from the RSB helper and removes common-core children and IRQ chip.

## Dependencies
Depends on Sunxi RSB core, OF matching, regmap RSB support, and common AXP20x MFD exports.

## Integration Points
This is the bus entry point for AXP PMICs wired to the Allwinner RSB bus. All regulator, power-supply, GPIO, ADC, and PEK child creation is handled by the common core.

## Risks
Only variants in the RSB match table can bind here; other AXP devices must use I2C. RSB addressing behavior, especially for AXP806 chained/slave modes, is finalized in the common core after regmap creation.

## Test/Build Signals
Build with Sunxi RSB and AXP20x. Runtime validation should include matching each supported compatible, successful RSB regmap transfers, common-core child creation, IRQ delivery, and remove cleanup.

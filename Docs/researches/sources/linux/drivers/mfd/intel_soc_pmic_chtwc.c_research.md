# Research: sources/linux/drivers/mfd/intel_soc_pmic_chtwc.c

## Purpose
This driver is the MFD core for the Intel Cherrytrail Whiskey Cove PMIC. It handles a multi-I2C-address PMIC through a custom 16-bit regmap and registers power-source, charger, region, and LED child devices.

## Important APIs/Data Structures
`cht_wc_regmap_cfg` uses custom byte read/write callbacks where high address bits select the I2C client address and low bits select the register. `cht_wc_regmap_irq_chip` maps level-1 PMIC IRQ bits. A DMI table records board-specific model IDs in `pmic->cht_wc_model`.

## Control Flow
Probe verifies ACPI `_HRV` equals 3, checks the IRQ, allocates PMIC state, applies optional DMI model data, initializes the custom regmap, adds a shared oneshot regmap IRQ chip, and registers child cells against the IRQ domain.

## Dependencies
It depends on ACPI, DMI, I2C SMBus byte operations, regmap, regmap IRQ, MFD core, and PM sleep helpers.

## Integration Points
It shares ACPI ID `INT34D3` with Broxton Whiskey Cove and uses `_HRV` to select the Cherrytrail variant. Child names include `cht_wcove_pwrsrc`, `cht_wcove_ext_chgr`, `cht_wcove_region`, and `cht_wcove_leds`.

## Risks
The callbacks temporarily change `client->addr`, which is fragile if concurrent I2C operations were introduced around the same client. Registers without encoded address are rejected.

## Test/Build Signals
Runtime signals include `_HRV` 3 acceptance, regmap IRQ domain creation, child registration, and suspend/resume IRQ disable/enable behavior. The driver is registered as a built-in I2C driver.

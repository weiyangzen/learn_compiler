# Research: sources/linux/drivers/mfd/intel_soc_pmic_bxtwc.c

## Purpose
This is the MFD core for the Intel Broxton Whiskey Cove PMIC. It exposes an SCU IPC-backed regmap, builds a hierarchy of regmap IRQ chips, and registers thermal, GPIO, region, TMU, BCU, ADC, USB-C, and charger child devices.

## Important APIs/Data Structures
`struct intel_soc_pmic` stores the SCU IPC device, regmap, IRQ, and IRQ chip data. `bxtwc_regmap_config` uses 16-bit logical register addresses and custom byte read/write callbacks that encode I2C address plus register offset into PMC PMIC access commands. Multiple `regmap_irq_chip` definitions model level-1 and chained PMIC interrupt blocks.

## Control Flow
Probe validates ACPI `_HRV` equals the Broxton Whiskey Cove revision, gets the platform IRQ and SCU IPC handle, initializes the custom regmap, adds the top-level IRQ chip, then adds chained IRQ chips and child devices for TMU, BCU, ADC, and charger domains. It registers base children and applies a charger IRQ unmask workaround. Suspend, resume, and shutdown disable or re-enable the parent IRQ.

## Dependencies
It depends on ACPI, platform devices, Intel SCU IPC, regmap custom callbacks, regmap IRQ, MFD core, and sysfs attribute helpers.

## Integration Points
It matches ACPI ID `INT34D3` when `_HRV` is 4, distinguishing it from Cherrytrail Whiskey Cove. Child drivers receive IRQ resources either from chained IRQ domains or top-level resources.

## Risks
The custom register addressing path must preserve I2C address selection. Chained IRQ domains depend on parent virtual IRQ lookup, and the hardware charger-mask workaround is required for charger interrupt delivery.

## Test/Build Signals
Runtime signals include successful `_HRV` filtering, regmap IRQ chip creation, child platform devices, admin sysfs `addr`/`val`, and IRQ disable/enable across PM paths.

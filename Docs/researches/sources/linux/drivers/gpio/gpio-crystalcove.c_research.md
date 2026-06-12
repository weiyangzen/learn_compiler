# Research: sources/linux/drivers/gpio/gpio-crystalcove.c

## Purpose
Intel Crystal Cove PMIC GPIO driver. It exposes 16 physical GPIOs plus virtual GPIO numbering for ACPI, and provides nested IRQ handling through PMIC regmap registers.

## Important APIs and Data Structures
`struct crystalcove_gpio` contains a gpiochip, PMIC regmap, IRQ bus mutex, and deferred IRQ update fields. `to_reg()` maps GPIO numbers to input/output control registers and special virtual GPIO `0x5e` to `GPIOPANELCTL`. The irqchip uses bus lock/sync unlock to batch mask and type updates.

## Control Flow
Probe gets a platform IRQ and parent `intel_soc_pmic`, allocates state, initializes 95-line gpiochip metadata, requests a threaded IRQ, sets up a threaded gpio irqchip, registers the gpiochip, and updates the IRQ domain bus token. GPIO direction/get/set operations translate each line to PMIC registers and use regmap operations. The threaded IRQ handler reads and clears GPIO IRQ status registers, then dispatches nested child IRQs.

## Dependencies
Depends on the Intel SoC PMIC MFD, regmap, platform IRQs, GPIO core, and threaded interrupt handling.

## Integration Points
Platform driver name is `crystal_cove_gpio`. It integrates with the parent PMIC through `dev_get_drvdata(pdev->dev.parent)` and shares the PMIC regmap. IRQs are nested and domain bus token is set to `DOMAIN_BUS_WIRED` to distinguish shared MFD fwnodes.

## Risks
Most virtual GPIOs return no-op success or zero because `to_reg()` only supports panel control. IRQ type and mask changes are deferred through shared fields, so the bus lock discipline is important. Unsupported trigger types fail except for physical GPIO edge modes.

## Test and Build Signals
Build requires PMIC MFD and regmap support. Runtime checks should include physical GPIO direction and value operations, virtual panel control access, threaded IRQ dispatch, debug output, and mask/type synchronization on bus unlock.

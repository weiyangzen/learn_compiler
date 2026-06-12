# Research: sources/linux/drivers/mfd/mt6360-core.c

## Purpose
This file is the I2C MFD core for the MediaTek/Richtek MT6360 PMU. It creates dummy I2C clients for multiple internal slave addresses, implements a custom multi-bank regmap bus with CRC support for PMIC/LDO banks, registers a regmap IRQ chip, and adds child devices.

## Important APIs and Data Structures
`struct mt6360_ddata` stores the four I2C clients, device, regmap, IRQ chip data, chip revision, and CRC table. `mt6360_irqs[]` lists charger, flash LED, Type-C, ADC, buck, and LDO events using `REGMAP_IRQ_REG_LINE()`. `mt6360_irq_chip` defines 16 PMU IRQ status/mask registers. Resource arrays assign named IRQs to ADC, charger, LED, and regulator children. `mt6360_devs[]` defines ADC, charger, LED, regulator, and TCPC children.

## Control Flow
Probe allocates state, creates dummy clients for TCPC, PMIC, and LDO addresses while using the real client for PMU, populates the CRC8 table, initializes the custom regmap, verifies vendor info, registers the regmap IRQ chip on `client->irq`, and adds children using the IRQ domain. Regmap reads decode the high-byte bank and low-byte address, apply PMIC/LDO address-size encoding, read optional CRC bytes, verify CRC, and copy values out. Writes similarly encode addresses and append CRC plus dummy byte for PMIC/LDO banks. Suspend/resume manage IRQ wake if the device may wake.

## Dependencies
The file depends on I2C SMBus block transfers, regmap custom bus APIs, CRC8 helpers, regmap-irq, MFD core, and cleanup-scope helpers for read-buffer allocation.

## Integration Points
Child drivers access the parent regmap across a unified 16-bit register address space. Named IRQ resources are mapped by `regmap_irq_get_domain(ddata->irq_data)`.

## Risks
The custom bus only permits raw reads/writes up to four bytes because of PMIC/LDO CRC access limits. Dummy-client creation loops through all but the PMU address and assumes the real client is the PMU. Several length calculations are subtle; an incorrect `val_size` can break CRC offsets or address-size encoding. IRQ registration passes flags `0`, so trigger behavior relies on platform IRQ configuration.

## Test and Build Signals
Build with I2C, CRC8, regmap, regmap-irq, and MT6360 children. Runtime signals include vendor ID recognition, successful CRC reads from PMIC/LDO banks, child probing, and named IRQ delivery to charger/LED/regulator/ADC drivers.

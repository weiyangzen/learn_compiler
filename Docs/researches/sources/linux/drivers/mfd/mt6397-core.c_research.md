# Research: sources/linux/drivers/mfd/mt6397-core.c

## Purpose
This file is the platform MFD core for multiple MediaTek PMICs connected through the SoC PMIC wrapper. It selects chip-specific child cells, reads chip ID, initializes the appropriate IRQ controller, and registers child devices.

## Important APIs and Data Structures
Resource arrays define RTC, key, power-controller, and accessory-detect resources for variants. Child arrays include `mt6323_devs`, `mt6328_devs`, `mt6357_devs`, `mt6331_mt6332_devs`, `mt6358_devs`, `mt6359_devs`, and `mt6397_devs`. `struct chip_data` contains the chip ID register, shift, cell array, cell count, and IRQ init callback. Static `chip_data` instances bind OF compatibles to either `mt6397_irq_init()` or `mt6358_irq_init()`.

## Control Flow
`mt6397_probe()` allocates `struct mt6397_chip`, obtains the parent regmap from the PMIC wrapper, fetches chip data from OF match data, reads and shifts the chip ID, stores driver data, obtains the parent IRQ, calls the chip-specific IRQ initializer, and registers child MFD devices using the resulting IRQ domain. On child registration failure it removes the IRQ domain and returns the error.

## Dependencies
The file depends on platform devices, OF match data, parent regmap provisioning by the MediaTek PMIC wrapper, MFD core, and IRQ initializers from `mt6397-irq.c` and `mt6358-irq.c`.

## Integration Points
It is the central parent for RTC, regulator, audio, key, LED, auxadc, accdet, pinctrl, and clock child drivers across supported PMIC variants. Child IRQ resources are mapped through `pmic->irq_domain`.

## Risks
`platform_get_irq()` errors are returned directly when `pmic->irq <= 0`; a zero IRQ is treated as an error. The MT6359 RTC cell reuses MT6358 RTC resources and compatible, which is likely intentional compatibility but worth validating. No remove callback unregisters PM notifier state from IRQ initializers, relying on devm and platform lifetime patterns. Child creation failures remove the IRQ domain but do not explicitly undo any requested threaded IRQ or PM notifier from the IRQ initializer.

## Test and Build Signals
Build with MediaTek PMIC wrapper, MT6397 MFD, and selected child drivers. Runtime validation includes chip ID logging/selection by compatible, correct child set per PMIC, IRQ delivery to keys/RTC/accessory events, and clean probe failure handling when the parent regmap is absent.

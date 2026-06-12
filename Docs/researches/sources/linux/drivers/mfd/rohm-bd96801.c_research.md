# Research: sources/linux/drivers/mfd/rohm-bd96801.c

## Purpose
This file is the MFD core for ROHM BD96801, BD96802, BD96805, and BD96806 scalable PMICs. It provides basic support: regmap setup, PMIC unlock, INTB and optional ERRB interrupt domains, watchdog IRQ routing, regulator IRQ resources, and child device registration.

## Important APIs/Data Structures
The central variant descriptor is `struct bd968xx`, which bundles regmap configuration, child cells, unlock register/value, INTB and ERRB IRQ chips, and resource arrays. `bd96801_i2c_probe()` consumes that descriptor. Variant data objects include `bd96801_data`, `bd96802_data`, `bd96805_data`, and `bd96806_data`. `bd96801_irq_chip_intb`, `bd96801_irq_chip_errb`, `bd96802_irq_chip_intb`, and `bd96802_irq_chip_errb` model the two physical interrupt lines.

## Control Flow
Probe selects variant data, requires a firmware node and an `intb` IRQ, treats `errb` as optional except for probe deferral, allocates a combined regulator resource array, initializes the regmap, writes the unlock value, registers the INTB regmap IRQ chip, maps all INTB resource IDs to Linux IRQs, maps the watchdog interrupt, optionally registers ERRB and maps ERRB resources, assigns resources into the static child cells, and calls `devm_mfd_add_devices()`.

## Dependencies
The file depends on I2C, firmware-node IRQ lookup, regmap, regmap-IRQ, MFD core, and ROHM BD96801/BD96802 register headers. It uses `subsys_initcall()` to bind early enough for boot-critical PMIC consumers.

## Integration Points
OF compatibles are `rohm,bd96801`, `rohm,bd96802`, `rohm,bd96805`, and `rohm,bd96806`. Children are watchdog and regulator devices with names tailored per variant. The regulator child receives pre-mapped IRQ resources from both INTB and optional ERRB domains; the watchdog child receives the WDT error IRQ.

## Risks
MFD core accepts a single IRQ domain, so this driver manually maps IRQs from two domains. Errors there would be hard to diagnose because children see already-mapped Linux IRQ numbers. The comment warns that INTB and ERRB share main status bits, which could cause extra empty sub-status reads. Static child cell arrays are mutated at probe time for resources. STBY-only configuration is explicitly unsupported.

## Test/Build Signals
Build coverage should include the MFD driver plus BD9680x regulator and watchdog children. Runtime signals are successful `intb` IRQ lookup, optional `errb` handling, PMIC unlock write, two regmap IRQ domains when ERRB exists, correctly named regulator IRQ resources, and successful child creation from `subsys_initcall()`.

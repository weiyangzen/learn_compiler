# Research: sources/linux/include/linux/mfd/da9150/core.h

## Purpose
This header defines the shared core state and exported accessors for the Dialog DA9150 MFD. It is the interface child drivers use to reach the parent I2C/regmap device, IRQ domain, and query interface.

## Important APIs/Data Structures
`struct da9150` holds the parent `device`, main `regmap`, fuel-gauge query-interface I2C client, regmap IRQ data, and IRQ base. Platform data is split into `struct da9150_pdata` and `struct da9150_fg_pdata`. APIs include QIF block reads/writes, single register read/write, masked bit updates, and bulk register transfers.

## Control Flow
DA9150 probe initializes the parent object, regmap, interrupt chip, and optional QIF client. Child drivers receive access to that object and call `da9150_reg_*` or `da9150_bulk_*` helpers to perform paged register I/O. Fuel-gauge paths can use QIF helpers directly.

## Dependencies
The header depends on Linux device, I2C, interrupt, and regmap types. It assumes the implementation supplies the exported helper functions and that register constants come from `da9150/registers.h`.

## Integration Points
Regmap IRQ users rely on the `DA9150_IRQ_*` numbering and `DA9150_NUM_IRQ_REGS`. Battery/fuel-gauge, charger, GPIO, ADC, and power-supply children integrate through this shared core data.

## Risks
The register address page bits are encoded with `DA9150_REG_PAGE_SHIFT`; consumers must not truncate `u16` registers to `u8`. QIF reads are separate from ordinary register I/O, so mixing paths can create hard-to-debug fuel-gauge failures.

## Test/Build Signals
Compilation should confirm all child drivers see `struct da9150` and helper prototypes. Runtime signals include successful IRQ registration, valid regmap reads across page boundaries, and fuel-gauge QIF transactions returning expected data lengths.

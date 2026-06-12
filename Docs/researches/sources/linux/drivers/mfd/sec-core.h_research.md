# Research: sources/linux/drivers/mfd/sec-core.h

## Purpose
This internal header declares the shared interfaces between Samsung PMIC bus frontends, common MFD logic, and IRQ setup code.

## Important APIs/Data Structures
It forward-declares `struct i2c_client`, exports `sec_pmic_pm_ops`, and declares `sec_pmic_probe()`, `sec_pmic_shutdown()`, and `sec_irq_init()`. The functions operate on `struct sec_pmic_dev`, `struct regmap`, and optional I2C client state from the public Samsung MFD headers.

## Control Flow
There is no runtime flow. `sec-i2c.c` and `sec-acpm.c` include this header to call common probe/shutdown and use the PM ops; `sec-common.c` and `sec-irq.c` provide the implementations.

## Dependencies
The header depends on surrounding includes to provide `struct device`, `struct regmap`, `struct sec_pmic_dev`, and `struct regmap_irq_chip_data`. It is intentionally minimal and protected by an include guard.

## Integration Points
This is the local ABI for Samsung PMIC MFD code. Frontend drivers pass initialized regmaps and IRQ numbers into `sec_pmic_probe()`, and common code calls `sec_irq_init()` to create regmap IRQ domains.

## Risks
Prototype drift would break multiple translation units. Because this header does not include all type definitions itself, include-order assumptions are part of its contract.

## Test/Build Signals
Compiling `sec-common.c`, `sec-i2c.c`, `sec-acpm.c`, and `sec-irq.c` is the relevant signal. Any mismatch in prototypes or missing type definitions will produce build failures.

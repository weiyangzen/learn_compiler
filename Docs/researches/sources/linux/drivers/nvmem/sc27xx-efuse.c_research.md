# Research: sources/linux/drivers/nvmem/sc27xx-efuse.c

## Purpose
Provides read-only Spreadtrum SC27xx PMIC eFuse access through a parent regmap with hardware spinlock synchronization.

## Important APIs/data structures
`struct sc27xx_efuse_variant_data` provides PMIC module-enable register. `struct sc27xx_efuse` stores regmap, hwspinlock, mutex, base, and variant data. `sc27xx_efuse_read()` reads one two-byte block.

## Control flow
Probe gets parent regmap, base from `reg`, hardware spinlock ID, specific hwspinlock, match data, then registers byte-stride NVMEM. Reads validate block and length, lock mutex and hwspinlock, enable controller, wait standby, program block index, start read, wait done, read data, clear done, disable controller, unlock, and copy shifted bytes.

## Dependencies
Uses regmap, hwspinlock, mutex, OF properties, NVMEM core, and poll timeouts.

## Integration points
Supports `sprd,sc2731-efuse` and `sprd,sc2730-efuse`; PMIC register offsets differ by variant.

## Risks
The controller is shared across subsystems, so lock failures or missing hwspinlock block access. Reads longer than a two-byte block are rejected. Failure paths try to disable the controller even after intermediate errors.

## Test/build signals
Logs cover regmap/base/hwspinlock acquisition failures, lock timeout, status poll timeout, and NVMEM registration failure.

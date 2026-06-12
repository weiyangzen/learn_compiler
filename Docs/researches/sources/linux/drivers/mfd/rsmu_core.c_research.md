# Research: sources/linux/drivers/mfd/rsmu_core.c

## Purpose
This file is the common MFD core for Renesas/IDT Synchronization Management Unit devices. It converts a bus-provided `struct rsmu_ddata` into PHC and character-device children for ClockMatrix, Sabre, and SnowLotus families.

## Important APIs/Data Structures
`rsmu_core_init()` and `rsmu_core_exit()` are exported to bus drivers. Static MFD cell arrays map device family to child names: `8a3400x-phc`/`8a3400x-cdev`, `82p33x1x-phc`/`82p33x1x-cdev`, and `8v19n85x-phc`/`8v19n85x-cdev`.

## Control Flow
`rsmu_core_init()` switches on `rsmu->type`, initializes `rsmu->lock`, and registers exactly two MFD children. Unsupported types return `-ENODEV`. `rsmu_core_exit()` destroys the mutex during bus-device removal.

## Dependencies
The file depends on MFD core, regmap indirectly through `struct rsmu_ddata`, OF-capable module infrastructure, and the internal `rsmu.h` header. It assumes bus drivers already allocated `rsmu`, assigned `dev`, `type`, and `regmap`, and installed it as driver data.

## Integration Points
The exported init/exit functions are called by `rsmu_i2c.c` and `rsmu_spi.c`. Children retrieve parent data and the regmap through the parent device.

## Risks
The core does not validate that `rsmu->regmap` is non-NULL; transport drivers must finish regmap setup first. Child arrays are selected only by enum type, so adding a new type requires updates here and in each bus frontend.

## Test/Build Signals
Compile coverage requires the MFD core and at least one RSMU bus driver. Runtime signals are successful child creation for each supported type and absence of "Unsupported RSMU device type" errors.

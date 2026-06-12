# Research: sources/linux/drivers/mfd/rsmu.h

## Purpose
This internal header connects the Renesas Synchronization Management Unit MFD core with its I2C and SPI transport drivers. It provides the shared SCSR base address and prototypes for core init/exit.

## Important APIs/Data Structures
The header includes the public `linux/mfd/rsmu.h` definition of `struct rsmu_ddata` and exports two internal functions: `rsmu_core_init(struct rsmu_ddata *rsmu)` and `rsmu_core_exit(struct rsmu_ddata *rsmu)`. It also defines `RSMU_CM_SCSR_BASE`, used by transport code to decide when page-register addressing applies.

## Control Flow
There is no executable control flow in this header. Bus drivers fill `struct rsmu_ddata`, initialize the regmap, and then call `rsmu_core_init()`. Remove paths call `rsmu_core_exit()`.

## Dependencies
The header depends on `linux/mfd/rsmu.h` for the public SMU data structures and enum types. It is included by `rsmu_core.c`, `rsmu_i2c.c`, and `rsmu_spi.c`.

## Integration Points
The important integration point is the internal ABI between bus-specific drivers and the common MFD core. `RSMU_CM_SCSR_BASE` must match the register address space expected by both I2C and SPI paging logic.

## Risks
Changing `RSMU_CM_SCSR_BASE` affects both transports' page-register decisions. Function prototypes must stay synchronized with the exported definitions in `rsmu_core.c`.

## Test/Build Signals
This header is covered by compiling `rsmu_core.c`, `rsmu_i2c.c`, and `rsmu_spi.c`. Include-order or prototype mismatches would surface as compile failures.

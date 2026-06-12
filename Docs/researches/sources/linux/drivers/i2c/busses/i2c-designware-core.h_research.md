# Research: sources/linux/drivers/i2c/busses/i2c-designware-core.h

## Purpose
This header defines the shared contract, register layout, bit fields, state flags, platform/model flags, core state structure, inline register helpers, and cross-file function prototypes for the Synopsys DesignWare I2C driver family.

## Important APIs/Data Structures
The main structure is `struct dw_i2c_dev`, containing device/regmap/MMIO pointers, clocks, reset, optional slave client, transfer state, IRQ, adapter, functionality, master/slave configs, FIFO depths, timings, bus locks, recovery info, capacitance, and hardware behavior flags. The header also defines register offsets such as `DW_IC_CON`, `DW_IC_DATA_CMD`, `DW_IC_INTR_STAT`, `DW_IC_ENABLE`, `DW_IC_STATUS`, and component registers; interrupt bits; abort source bits; functionality defaults; and flags like `ACCESS_POLLING`, `ARBITRATION_SEMAPHORE`, `MODEL_AMD_NAVI_GPU`, and `MODEL_WANGXUN_SP`.

## Control Flow
The header does not execute top-level control flow, but its inline helpers participate directly in runtime behavior. `__i2c_dw_enable()` sets `STATUS_ACTIVE` and writes enable. `__i2c_dw_disable_nowait()` clears enable and active state. `__i2c_dw_write_intr_mask()` abstracts real IRQ masking versus software masking in polling mode. `i2c_dw_configure()` invokes slave and master configuration helpers.

## Dependencies
It depends on Linux I2C types, completions, IRQ return types, PM ops, regmap, and bit macros. It conditionally declares slave, BayTrail, and AMD PSP hooks based on Kconfig symbols.

## Integration Points
All DesignWare implementation files include this header. Common code owns initialization and PM, master code owns master transfer, slave code owns slave callbacks, platform/PCI files populate `dw_i2c_dev`, and BayTrail/AMD PSP files supply semaphore callbacks. The header is the ABI between these compilation units.

## Risks
Changes to register constants, interrupt masks, or `struct dw_i2c_dev` fields affect many files. The software status bits and polling interrupt mask are shared between ISR and transfer paths, so semantic drift can create races. Conditional stubs for slave mode mean callers must tolerate no-op behavior when `CONFIG_I2C_SLAVE` is disabled.

## Test/Build Signals
Build signals include successful compilation of all DesignWare objects with different Kconfig combinations: master-only, slave-enabled, polling, BayTrail semaphore, AMD PSP semaphore, PCI, and platform. Runtime coverage is indirect through all drivers that consume the definitions.

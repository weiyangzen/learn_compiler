# Research: sources/linux/drivers/mfd/stw481x.c

## Purpose

This file is the I2C MFD core driver for STw4810/STw4811 PMICs. It initializes a regmap, reads one-time-programmable power-control registers for diagnostics, and registers a VMMC regulator child.

## Important APIs/Data Structures

- `stw481x_get_pctl_reg()` accesses the separate power-control address space through high/low selector registers.
- `stw481x_startup()` reads status/configuration registers and logs voltage and power-control state.
- `stw481x_cells[]` contains the `"stw481x-vmmc-regulator"` child.
- `stw481x_regmap_config` defines an 8-bit I2C regmap.
- `stw481x_probe()` allocates state, initializes regmap, runs startup, and creates children.

## Control Flow

Probe allocates `struct stw481x`, stores it as I2C client data, initializes the regmap, and calls `stw481x_startup()`. Startup reads configuration registers, selects and verifies power-control register addresses, decodes VCORE, VPLL, VAUX, VMMC, thermal warning, wakeup, and GPO state, then returns. Probe attaches the core state as platform data to the child cell and calls `devm_mfd_add_devices()`.

## Dependencies

The file depends on I2C, regmap, MFD core, and STw481x definitions from `<linux/mfd/stw481x.h>`.

## Integration Points

The driver binds to `"st,stw4810"` and `"st,stw4811"` DT compatibles. The regulator child receives a pointer to the parent state as platform data and can use the shared regmap.

## Risks

The driver can only access non-USB register ranges, as documented in the file. Startup is diagnostic-heavy and any failed read aborts probe. Power-control register access depends on write-then-readback selector verification; selector failure returns `-EIO`. Only one child is registered, so other chip functions are out of scope here.

## Test/Build Signals

Build signals include resolving STw481x register macros and child platform data. Runtime signals include successful startup logs, correct decoding of OTP voltage fields, successful VMMC regulator child creation, and failure paths for selector verification or regmap I/O errors.

# Research: sources/linux/drivers/i2c/busses/i2c-designware-common.c

## Purpose
This file is the shared core for Synopsys DesignWare I2C adapters. It handles register-map setup, firmware timing parsing, mode switching, hardware initialization, FIFO detection, bus-lock wrappers, abort/error decoding, adapter registration, interrupt dispatch, and runtime/system PM common to platform and PCI front-ends.

## Important APIs/Data Structures
It operates on `struct dw_i2c_dev` from `i2c-designware-core.h`. Exported APIs include `i2c_dw_init()`, `i2c_dw_fw_parse_and_configure()`, `i2c_dw_prepare_clk()`, `i2c_dw_disable()`, `i2c_dw_probe()`, `i2c_dw_set_mode()`, `i2c_dw_wait_bus_not_busy()`, `i2c_dw_handle_tx_abort()`, `i2c_dw_scl_hcnt()`, and `i2c_dw_scl_lcnt()`. It defines `i2c_dw_algo`, `i2c_dw_quirks`, and `i2c_dw_dev_pm_ops`.

## Control Flow
Front-end drivers allocate/populate `dw_i2c_dev`, parse firmware via `i2c_dw_fw_parse_and_configure()`, call `i2c_dw_configure()`, then `i2c_dw_probe()`. Probe initializes or detects regmap access width/endianness, configures SDA hold time, detects FIFO size, calls `i2c_dw_probe_master()`, initializes hardware with `i2c_dw_init()`, sets adapter callbacks, masks interrupts, requests IRQ unless polling mode is selected, and registers the adapter. Runtime suspend disables the controller and clocks unless shared with PUNIT; resume prepares clocks and reinitializes the controller.

## Dependencies
The file depends on regmap, firmware properties, ACPI, OF, DMI quirks, runtime PM, clocks, and the master/slave helper modules. It imports hardware timing constants from the I2C core and register definitions from `i2c-designware-core.h`.

## Integration Points
Platform, PCI, AMD ISP, BayTrail, AMD PSP, master, and slave files use this module. OF and ACPI contribute timing and capability data; DMI suppresses broken ACPI timing on listed systems. IRQ dispatch routes to master or slave ISR based on `dev->mode`.

## Risks
Register access autodetection must happen before any regmap use and relies on the component type register. Timing validation only accepts standard DesignWare-supported speeds. Disable paths include abort handling for held-master states; timeout here can leave hardware active. Runtime PM must avoid suspending adapters needed by ACPI operation regions.

## Test/Build Signals
Build requires DesignWare common namespace users and optional ACPI/OF paths. Runtime signals include recognized component type, valid speed, FIFO depth detection, adapter registration, IRQ request or polling setup, successful suspend/resume, and meaningful TX abort diagnostics for NACK, arbitration lost, invalid general call, or hardware errors.

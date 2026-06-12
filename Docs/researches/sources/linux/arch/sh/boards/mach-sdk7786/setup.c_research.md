# Research: sources/linux/arch/sh/boards/mach-sdk7786/setup.c

## Purpose
This file is the main board-support description for `mach-sdk7786`. It turns Renesas Technology Europe SDK7786 Support. Copyright (C) 2010  Matt Fleming Copyright (C) 2010  Paul Mundt into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `sdk7786_i2c_setup`, `sdk7786_mode_pins`, `sdk7786_pcie_clk_enable`, `sdk7786_pcie_clk_disable`, `sdk7786_clk_init`, `sdk7786_restart`, `sdk7786_power_off`. Important platform devices are `heartbeat_device`, `smsc911x_device`, `smbus_fpga_device`, `smbus_pcie_device`. Resource tables include `heartbeat_resource`, `smsc911x_resources`, `smbus_fpga_resource`, `smbus_pcie_resource`. Machine-vector hooks are carried by `mv_sdk7786`. Notable kernel-facing APIs used here are `platform_add_devices`, `device_initcall`, `pm_power_off`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/platform_device.h`, `linux/io.h`, `linux/regulator/fixed.h`, `linux/regulator/machine.h`, `linux/smsc911x.h`, `linux/i2c.h`, `linux/irq.h`, .... It also depends on kernel services reached through `platform_add_devices`, `device_initcall`, `pm_power_off`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `sdk7786_devices_setup`; device registration reaches `heartbeat_device`, `smsc911x_device`, `smbus_fpga_device`, `smbus_pcie_device`; machine-vector attachment uses `mv_sdk7786`; shutdown integration installs `pm_power_off`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `sdk7786_devices_setup`; expected devices should register, notably `heartbeat_device`, `smsc911x_device`, `smbus_fpga_device`, `smbus_pcie_device`; power-off should follow the board callback rather than hanging.

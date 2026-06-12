# Research: sources/linux/drivers/w1/masters/Makefile

## Purpose
This Makefile maps 1-Wire bus master Kconfig symbols to their driver object files.

## Important APIs/data structures
The object mappings are direct: `CONFIG_W1_MASTER_AMD_AXI` to `amd_axi_w1.o`, `W1_MASTER_MATROX` to `matrox_w1.o`, `W1_MASTER_DS2490` to `ds2490.o`, `W1_MASTER_DS2482` to `ds2482.o`, `W1_MASTER_MXC` to `mxc_w1.o`, `W1_MASTER_GPIO` to `w1-gpio.o`, `HDQ_MASTER_OMAP` to `omap_hdq.o`, `W1_MASTER_SGI` to `sgi_w1.o`, and `W1_MASTER_UART` to `w1-uart.o`.

## Control flow
Kbuild includes each object when its config symbol evaluates to built-in or module. No composite objects are defined here; each driver is a standalone object.

## Dependencies
The dependencies are inherited from `masters/Kconfig`. This file depends on the corresponding C files existing under the same directory.

## Integration points
Top-level `drivers/w1/Makefile` descends into this directory. Each object registers with its bus framework and the W1 core through `w1_add_master_device()` in its C implementation.

## Risks
Symbol/object name mismatches break builds or module naming expectations. Because this Makefile is simple, most risk comes from Kconfig drift or missing source files.

## Test/build signals
Build each master config as built-in and module where supported, and confirm the expected `.o` or module is produced. The listed object names should match module names described in Kconfig help where applicable.

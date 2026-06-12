# Research: sources/linux/arch/powerpc/boot/cpm-serial.c

## Purpose
This file implements a serial console driver for the boot wrapper on Freescale CPM1/CPM2 platforms. It assumes firmware or platform code has already configured the port and then exposes open/putc/getc/tstc operations to the wrapper runtime.

## Important APIs / Data Structures
Key structures model CPM hardware blocks: `struct cpm_scc`, `struct cpm_smc`, `struct cpm_param`, and `struct cpm_bd`. The exported initializer is `cpm_console_init(void *devp, struct serial_console_data *scdp)`. Internal function-pointer slots (`do_cmd`, `enable_port`, `disable_port`) abstract over CPM1 vs CPM2 and SMC vs SCC differences.

## Control Flow
Initialization detects port type from the device tree, resolves MMIO pointers, locates CPM command registers and muram, chooses the correct command and enable/disable helpers, places buffer descriptors in muram, and fills the `serial_console_data` vtable. At runtime, `cpm_serial_open()` initializes descriptors and parameter RAM, `cpm_serial_putc()` transmits one byte, `cpm_serial_tstc()` polls receive state, and `cpm_serial_getc()` blocks until input arrives.

## Dependencies
It depends on boot-wrapper headers (`types.h`, `io.h`, `ops.h`, `page.h`) and on a compatible flattened device tree that exposes CPM command properties, register mappings, and muram layout.

## Integration Points
The boot-wrapper serial-console selection logic can bind this implementation when it discovers CPM UART nodes. Board wrappers that rely on CPM early output indirectly depend on this file being present in `src-wlib-$(CONFIG_CPM)`.

## Risks
The code assumes a particular muram layout, command-register semantics, and device-tree property shape. Incorrect DT mappings or firmware-initialized hardware state can break console I/O very early, when debugging alternatives are limited.

## Test / Build Signals
Build signals are successful inclusion when `CONFIG_CPM` is set. Runtime signals include early serial output on CPM boards, proper transmit restart behavior, and usable input polling through the wrapper console.

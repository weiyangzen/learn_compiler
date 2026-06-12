# Research: sources/linux/drivers/tty/serial/jsm/Makefile

## Purpose
This Makefile wires the Digi JSM serial driver into the kernel build. It builds a composite `jsm.o` object when `CONFIG_SERIAL_JSM` is enabled.

## Important APIs and Data Structures
The build target is `obj-$(CONFIG_SERIAL_JSM) += jsm.o`. The composite object list is `jsm-objs := jsm_driver.o jsm_neo.o jsm_tty.o jsm_cls.o`, which combines PCI discovery, Neo board operations, shared TTY/serial-core glue, and Classic board operations into one module or built-in object.

## Control Flow
Kbuild evaluates `CONFIG_SERIAL_JSM`; if enabled, it compiles the four listed objects and links them into `jsm.o`. This report's work-item files include `jsm_driver.o`, `jsm_neo.o`, and `jsm_cls.o`; `jsm_tty.o` is a required build dependency but is outside this source subset.

## Dependencies
The Makefile depends on the parent Kconfig symbol `CONFIG_SERIAL_JSM` and Kbuild's composite-object rules. The source objects depend on serial core, PCI, TTY, and the shared `jsm.h` header.

## Integration Points
The resulting `jsm.o` contains the module init/exit code from `jsm_driver.c`, board-specific operation tables from `jsm_neo.c` and `jsm_cls.c`, and UART/TTY helpers from `jsm_tty.c`. It is included by the parent serial drivers build.

## Risks
The object list is order-sensitive only in the normal Kbuild sense, but removing `jsm_tty.o` would leave unresolved references such as `jsm_tty_init()`, `jsm_uart_port_init()`, `jsm_remove_uart_port()`, `jsm_input()`, and `jsm_check_queue_flow_control()`. Enabling `CONFIG_SERIAL_JSM` without matching PCI/serial-core dependencies would fail at compile or link time.

## Test and Build Signals
Build validation is a kernel build with `CONFIG_SERIAL_JSM=m` or `y` producing `drivers/tty/serial/jsm/jsm.o`. Link success confirms all cross-file symbols from `jsm.h` are satisfied.

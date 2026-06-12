# Research: sources/linux/drivers/tty/serdev/Makefile

## Purpose
Builds the serdev core and optional tty-port controller objects according to Kconfig selections.

## Important APIs/Data Structures
`serdev-objs := core.o` defines the composite object for the serdev bus module/built-in unit. `obj-$(CONFIG_SERIAL_DEV_BUS) += serdev.o` includes the core. `obj-$(CONFIG_SERIAL_DEV_CTRL_TTYPORT) += serdev-ttyport.o` includes tty-port glue.

## Control Flow
Kbuild first composes `serdev.o` from `core.o`, then includes that object when `CONFIG_SERIAL_DEV_BUS` is enabled. The tty-port controller is compiled independently when its boolean config is enabled.

## Dependencies
Depends on the Kconfig symbols in the same directory and on Kbuild composite-object rules. Source dependencies are `core.c` and `serdev-ttyport.c`.

## Integration Points
The Makefile connects the serdev directory to the wider tty build. Its object names match exported APIs used by serial drivers and client drivers through `<linux/serdev.h>`.

## Risks
Because `serdev-ttyport.o` is separate from `serdev.o`, config dependency correctness is important to avoid unresolved symbols against the serdev core. Any future split of core code must update `serdev-objs`.

## Test/Build Signals
Expected build signals are `core.o` only for `SERIAL_DEV_BUS`, both objects for built-in serdev with tty-port support, and no objects when serdev is disabled.

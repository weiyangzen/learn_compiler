# Research: sources/linux/drivers/net/can/usb/etas_es58x/Makefile

## Purpose

The `etas_es58x/Makefile` defines how the ETAS ES58X USB CAN/CAN FD driver is built as a composite kernel object when `CONFIG_CAN_ETAS_ES58X` is enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_CAN_ETAS_ES58X) += etas_es58x.o` selects the module/object based on the Kconfig symbol.
- `etas_es58x-y = es58x_core.o es58x_devlink.o es581_4.o es58x_fd.o` lists the object files linked into the composite driver.

## Control Flow

There is no runtime control flow in this Makefile. At build time, Kbuild creates `etas_es58x.o` by linking the common USB/netdevice core, devlink information support, ES581.4 protocol support, and ES582.1/ES584.1 CAN FD protocol support.

## Dependencies

The Makefile depends on the surrounding kernel Kbuild system and a Kconfig symbol named `CONFIG_CAN_ETAS_ES58X`. The linked source files depend on Linux USB, SocketCAN, devlink, CRC16, and protocol-specific ETAS headers.

## Integration Points

- Integrates the four ETAS source objects into one driver module/object named `etas_es58x`.
- The common core references symbols exported by the protocol files (`es581_4_param`, `es581_4_ops`, `es58x_fd_param`, `es58x_fd_ops`) and devlink file (`es58x_dl_ops`), so all listed objects are required for a complete link.

## Risks

- Omitting any object from `etas_es58x-y` causes unresolved references from `es58x_core.c`.
- The Makefile alone does not declare Kconfig dependencies; USB, CAN, CAN_DEV, and DEVLINK requirements must be handled by the parent Kconfig.
- Build errors in any member object fail the composite driver.

## Test/Build Signals

- A minimal build signal is that enabling `CONFIG_CAN_ETAS_ES58X` compiles and links `etas_es58x.o` from all four objects.
- Link validation should confirm protocol-specific symbols and `es58x_dl_ops` resolve.
- Runtime coverage must come from the compiled driver files, since this Makefile has no executable logic.

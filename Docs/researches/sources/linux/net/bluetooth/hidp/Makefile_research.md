# Research: sources/linux/net/bluetooth/hidp/Makefile

## Purpose

This Makefile wires the HIDP implementation into the Linux kernel build. It maps `CONFIG_BT_HIDP` to the `hidp` object/module and lists the source objects that compose it.

## Important APIs and Data Structures

- `obj-$(CONFIG_BT_HIDP) += hidp.o` makes HIDP conditional on the Kconfig option.
- `hidp-objs := core.o sock.o` defines the composite object from protocol/session logic and socket/ioctl logic.

## Control Flow

When `CONFIG_BT_HIDP` is enabled as built-in or module, kbuild builds `core.o` and `sock.o`, links them into `hidp.o`, and then either links the composite into vmlinux or emits it as the `hidp` module.

## Dependencies

- Depends on the Kconfig option defined in `hidp/Kconfig`.
- Depends on `core.c` providing module init/exit and protocol implementation.
- Depends on `sock.c` providing HIDP socket family registration helpers called by `core.c`.
- Uses normal kernel composite-object kbuild semantics.

## Integration Points

- Integrates HIDP with the Bluetooth subtree build.
- Ensures the public HIDP entry points in `hidp.h` can be split between `core.o` and `sock.o` while still producing one loadable module.

## Risks

- Omitting either object breaks link-time references: `core.c` calls socket init/cleanup, and `sock.c` calls connection-management APIs in `core.c`.
- Renaming the module target or object list would need matching updates to module aliases, documentation, and any external expectations for the `hidp` module name.

## Test and Build Signals

- `CONFIG_BT_HIDP=m` should build a single `hidp.ko` containing symbols from both `core.o` and `sock.o`.
- `CONFIG_BT_HIDP=y` should link both objects into the kernel without unresolved HIDP symbols.
- A useful static check is confirming `hidp_init_sockets()` and `hidp_cleanup_sockets()` resolve from `sock.o` when linking `core.o`.

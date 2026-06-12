# Research: sources/linux/drivers/net/xen-netback/Makefile

## Purpose
This Makefile defines how the Xen network backend driver is built when `CONFIG_XEN_NETDEV_BACKEND` is enabled.

## Important APIs/data structures
It declares `obj-$(CONFIG_XEN_NETDEV_BACKEND) := xen-netback.o`, making the backend conditional on the kernel config symbol. The composite object `xen-netback-y` is built from `netback.o`, `xenbus.o`, `interface.o`, `hash.o`, and `rx.o`.

## Control flow
There is no runtime control flow. Build-time control is simple: if the config symbol is enabled, Kbuild links the listed object files into `xen-netback.o`; otherwise no backend object is produced from this directory.

## Dependencies
It depends on Kbuild conventions and on the named source files being present and buildable as parts of one module/built-in object.

## Integration points
`hash.c` and `common.h` are part of this object. The final `xen-netback.o` integrates with Xen xenbus, netback data path, interface management, RX handling, and hash control code.

## Risks
Adding or removing object names changes which code participates in the Xen netback driver. Missing `hash.o` would remove hash control support even though prototypes remain in `common.h`.

## Test/build signals
The main signal is a successful kernel build with `CONFIG_XEN_NETDEV_BACKEND=y` or `m`. Build logs should show `xen-netback.o` linked from all listed objects.

# Research: sources/linux/net/l3mdev/Makefile

## Purpose
This Makefile adds the L3 master device core object to the networking build.

## Important APIs/data structures
The key Kbuild line is `obj-y += l3mdev.o`, making `l3mdev.c` a built-in object whenever the directory is included by the parent networking build.

## Control flow
Kbuild descends into `net/l3mdev` from the parent Makefile and unconditionally includes `l3mdev.o` for that directory. Feature exposure is controlled by Kconfig and callers rather than a module-specific object name here.

## Dependencies
The file depends on the parent networking Makefile selecting this directory under the appropriate configuration. `l3mdev.o` itself depends on netdevice and FIB rule symbols.

## Integration points
This bridges the `NET_L3_MASTER_DEV` configuration and the exported helper functions implemented in `l3mdev.c`.

## Risks
Changing `obj-y` to a conditional or module object would affect symbol availability for routing and device code that expects l3mdev helpers in the core networking image.

## Test/build signals
Build signals include `net/l3mdev/l3mdev.o` appearing in built-in networking builds and successful linkage of users of exported l3mdev helpers.

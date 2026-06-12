# Research: sources/linux/drivers/staging/most/net/Makefile

## Purpose
This Makefile builds the MOST networking staging component.

## Important APIs and Data Structures
`obj-$(CONFIG_MOST_NET)` emits `most_net.o`, and `most_net-objs` links that module from `net.o`.

## Control Flow
The kernel build system compiles `net.c` and links it into the `most_net` module when `CONFIG_MOST_NET` is enabled.

## Dependencies
The file depends on the `CONFIG_MOST_NET` Kconfig symbol and the network component implementation in `net.c`.

## Integration Points
It is reached from the top-level MOST Makefile. The built module is the networking userspace-facing component described by `net/Kconfig`.

## Risks
The Makefile only names one object, so any future split of the networking component must update `most_net-objs`. A mismatch between Kconfig module naming and object naming would confuse packaging and module loading.

## Test and Build Signals
Build signals include generation of `most_net.o` from `net.o` for modular or built-in builds. Runtime validation depends on the implementation registering with MOST core and the networking stack.

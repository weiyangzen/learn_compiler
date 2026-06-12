# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/Makefile

## Purpose

This Makefile defines how the Marvell Octeon EP Ethernet driver is composed into the kernel build.

## Important APIs and Data Structures

- `obj-$(CONFIG_OCTEON_EP) += octeon_ep.o` makes the aggregate object conditional on the Kconfig option.
- `octeon_ep-y` lists component objects: main driver, CN9K PF support, TX/RX paths, ethtool support, control mailbox, control network protocol, PF/VF mailbox, and CNXK PF support.

## Control Flow

There is no runtime control flow. Kbuild combines the listed objects into `octeon_ep.o` when `CONFIG_OCTEON_EP` is enabled.

## Dependencies

This file depends on the Kbuild variable set by `Kconfig`. The object list assumes each corresponding `.c` file supplies symbols referenced by the common driver and hardware setup paths.

## Integration Points

The Makefile integrates the Octeon EP directory with the kernel networking build. The source files covered in this work item are part of the `octeon_ep-y` object list except headers and Kconfig itself.

## Risks

Adding a source file without updating `octeon_ep-y` can leave required symbols unresolved. Removing or reordering objects usually should not affect linking, but missing hardware-generation objects would break device ID setup paths in the main driver.

## Test and Build Signals

The primary signal is a successful kernel or module build with `CONFIG_OCTEON_EP` enabled. Linker errors for missing `octep_*` symbols indicate object-list drift.

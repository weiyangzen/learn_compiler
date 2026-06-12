# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/Makefile

## Purpose
This Makefile defines the VF driver's kbuild objects. It builds the composite `octeon_ep_vf.o` target when `CONFIG_OCTEON_EP_VF` is enabled.

## Important APIs/Data Structures
The important kbuild variables are `obj-$(CONFIG_OCTEON_EP_VF)` and `octeon_ep_vf-y`. The composite object includes `octep_vf_main.o`, CN9K/CNXK chip setup, TX/RX queue files, VF mailbox, and VF ethtool support.

## Control Flow
kbuild first checks `CONFIG_OCTEON_EP_VF`. When enabled, it builds each object listed in `octeon_ep_vf-y` and links them into `octeon_ep_vf.o`, which becomes built-in or a module depending on the config value.

## Dependencies
The Makefile depends on Kconfig exposing `CONFIG_OCTEON_EP_VF` and on the listed C files being present. It assumes all referenced objects compile against the kernel networking, PCI, and driver-local headers.

## Integration Points
The object list is the concrete link set for the VF driver. `octep_vf_main.o` provides module init and PCI driver registration; chip objects fill `hw_ops`; TX/RX objects implement queue operations; mailbox and ethtool objects provide PF coordination and user diagnostics.

## Risks
Omitting one object can leave unresolved symbols, especially chip setup, queue setup, mailbox, or ethtool ops referenced by `octep_vf_main.c`. Adding new source files requires updating this list or build coverage will be incomplete.

## Test/Build Signals
The main signal is a successful kernel or module build with `CONFIG_OCTEON_EP_VF`. Link errors directly indicate missing object dependencies or symbol mismatches in the VF implementation.

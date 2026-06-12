# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/Makefile

## Purpose
This Makefile builds the shared Wangxun `libwx` object used by Wangxun PF and VF Ethernet drivers.

## important APIs/data structures
`obj-$(CONFIG_LIBWX) += libwx.o` declares the composite library object. `libwx-objs` is composed from `wx_hw.o`, `wx_lib.o`, `wx_ethtool.o`, `wx_ptp.o`, `wx_mbx.o`, `wx_sriov.o`, `wx_vf.o`, `wx_vf_lib.o`, and `wx_vf_common.o`.

## control flow
There is no runtime control flow in the Makefile. Kbuild compiles the listed component objects and links them into `libwx.o` when `CONFIG_LIBWX` is enabled or modular.

## Dependencies
The build depends on `CONFIG_LIBWX` from Wangxun Kconfig. The component list signals dependencies on hardware helpers, shared library routines, ethtool support, PTP, mailbox communication, SR-IOV, and VF support.

## integration points
The parent Wangxun Makefile descends into this directory when `LIBWX` is selected. Wangxun PF and VF drivers rely on this composite object for common functionality rather than duplicating support code in each driver directory.

## Risks
The composite object must include all helpers referenced by Wangxun drivers; removing a component can cause unresolved symbols at link time. Adding new shared library source files requires appending them to `libwx-objs`. Because the object is selected by multiple drivers, any API or link change has cross-driver blast radius.

## test/build signals
Build with any Wangxun driver enabled and confirm `libwx.o` links from all nine listed component objects. Link failures involving `wx_*` symbols are the primary signal that this component list or `LIBWX` selection is incomplete.

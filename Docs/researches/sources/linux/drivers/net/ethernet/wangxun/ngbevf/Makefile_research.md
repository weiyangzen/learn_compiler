# Research: sources/linux/drivers/net/ethernet/wangxun/ngbevf/Makefile

## Purpose
This Makefile defines the Wangxun 1GbE virtual-function driver module build.

## important APIs/data structures
The key build entries are `obj-$(CONFIG_NGBE) += ngbevf.o` and `ngbevf-objs := ngbevf_main.o`. There are no runtime data structures in the Makefile.

## control flow
Kbuild builds `ngbevf.o` when `CONFIG_NGBE` is enabled. The module is composed only of `ngbevf_main.o` plus shared objects selected elsewhere.

## Dependencies
The module depends on `ngbevf_main.c` and shared libwx VF/common support. It is tied to the same Kconfig symbol as the PF ngbe driver in this snapshot.

## integration points
This file links the VF-specific PCI driver entry points with the kernel build system.

## Risks
Using `CONFIG_NGBE` for both PF and VF means VF module availability follows PF config selection. Any additional VF source file must be added here or linking will fail.

## test/build signals
Successful module build with `CONFIG_NGBE` enabled should produce `ngbevf.o`/`ngbevf.ko` from `ngbevf_main.o`.

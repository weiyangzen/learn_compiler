# Research: sources/linux/drivers/scsi/bfa/Makefile

## Purpose

This Makefile declares how the Linux kernel build system composes the Brocade/BFA Fibre Channel SCSI driver object. It selects `bfa.o` when `CONFIG_SCSI_BFA_FC` is enabled and lists the constituent object files that are linked into that composite module/object.

## Important APIs/Data Structures

The key build variables are `obj-$(CONFIG_SCSI_BFA_FC)` and `bfa-y`. `obj-$(...) := bfa.o` makes `bfa.o` conditional on the Kconfig symbol. The `bfa-y` lines enumerate object files for the driver core, initiator mode, attributes, debugfs, bsg, IOC hardware variants, FCS logic, port logic, FCP initiator logic, and service/core helpers.

There are no C APIs or runtime data structures in this file; its data structure is the kbuild object list.

## Control Flow

At build time, kbuild evaluates `CONFIG_SCSI_BFA_FC`. If enabled, it builds the listed `.o` files from matching `.c` sources and links them into the composite `bfa.o`. If the symbol is disabled, this directory contributes no `bfa.o` through this Makefile.

## Dependencies

The file depends on Linux kbuild semantics for `obj-*` and `<module>-y` composite object lists. The listed object names imply source-file dependencies in the same directory: `bfad`, `bfad_im`, `bfad_attr`, `bfad_debugfs`, `bfad_bsg`, `bfa_ioc`, `bfa_ioc_cb`, `bfa_ioc_ct`, `bfa_hw_cb`, `bfa_hw_ct`, `bfa_fcs`, `bfa_fcs_lport`, `bfa_fcs_rport`, `bfa_fcs_fcpim`, `bfa_fcbuild`, `bfa_port`, `bfa_fcpim`, `bfa_core`, and `bfa_svc`.

## Integration Points

This Makefile integrates the BFA driver directory with the kernel SCSI build. It is the build-time aggregation point that turns many implementation files into one driver object selected by `CONFIG_SCSI_BFA_FC`.

## Risks

Build ordering and object inclusion are the main risks. Removing an object can produce missing symbols at link time or silently drop functionality. Adding an object without the corresponding source file or required Kconfig dependency can break the build. Because all objects are linked into one composite, duplicate global symbols across listed sources would also surface here.

## Test/Build Signals

The primary signal is kernel build success with `CONFIG_SCSI_BFA_FC=y` or `m`. A disabled config should omit `bfa.o`. Link errors for unresolved symbols, duplicate symbols, or missing source-derived objects point back to this object list.

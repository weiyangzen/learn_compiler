# Research: sources/linux/drivers/scsi/qla4xxx/Makefile

## Purpose
This Makefile defines the qla4xxx driver object composition and connects it to the `CONFIG_SCSI_QLA_ISCSI` Kconfig symbol.

## Important APIs/data structures
`qla4xxx-y` lists the linked object files: OS glue, initialization, mailbox, IOCB, ISR, 82xx/NVRAM/debug/attribute/BSG/83xx support. `obj-$(CONFIG_SCSI_QLA_ISCSI) += qla4xxx.o` builds the composite driver when configured.

## Control flow
There is no runtime control flow. Kbuild collects the listed object files into `qla4xxx.o`; the Kconfig symbol determines whether that object is omitted, built in, or built as a module.

## Dependencies
The object list assumes all referenced C files compile against common qla4xxx headers and provide the expected symbols for probe, firmware, reset, sysfs, BSG, and interrupt paths. The Makefile depends on the Kbuild composite-object convention.

## Integration points
This file is the build integration point for implementation files such as `ql4_83xx.c`, `ql4_attr.c`, `ql4_bsg.c`, and `ql4_dbg.c`. Adding a new qla4xxx source file with externally referenced symbols requires adding its object here.

## Risks
Omitting an object can produce link failures or missing runtime functionality. Adding hardware-specific code unconditionally increases build coverage requirements for all configured qla4xxx targets, including older ISP4XXX adapters.

## Test/build signals
Useful signals are successful built-in and module builds of `CONFIG_SCSI_QLA_ISCSI`, no unresolved qla4xxx symbols, and expected module contents when inspecting `qla4xxx.o` or the built `.ko`.

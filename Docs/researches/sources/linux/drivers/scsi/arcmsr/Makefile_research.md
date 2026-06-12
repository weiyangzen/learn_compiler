# Research: sources/linux/drivers/scsi/arcmsr/Makefile

## Purpose

`arcmsr/Makefile` defines how the ARECA ARCMSR SCSI RAID controller driver is built inside the Linux kernel SCSI tree. It composes the `arcmsr` module from attribute and HBA implementation objects and gates the final object on `CONFIG_SCSI_ARCMSR`.

## Important APIs and Data Structures

This file contains kbuild variables rather than C APIs or data structures.

`arcmsr-objs := arcmsr_attr.o arcmsr_hba.o` declares that the linked `arcmsr.o` driver object is built from `arcmsr_attr.o` and `arcmsr_hba.o`. `obj-$(CONFIG_SCSI_ARCMSR) := arcmsr.o` includes the composed object when the kernel configuration selects the ARCMSR SCSI driver.

## Control Flow

There is no runtime control flow. Build-time flow is controlled by kbuild: when `CONFIG_SCSI_ARCMSR` is `y` or `m`, kbuild compiles the two component objects, links them into `arcmsr.o`, and then either links it into the kernel image or emits it as a module depending on the config value.

## Dependencies

The Makefile depends on the Linux kernel kbuild system and on the presence of `arcmsr_attr.c` and `arcmsr_hba.c` in the same directory. It also depends on Kconfig defining `CONFIG_SCSI_ARCMSR`.

## Integration Points

The file integrates the ARCMSR driver directory with the parent SCSI build. The resulting `arcmsr.o` supplies the compiled code for ARECA PCI-X/PCI-Express SATA RAID controller support when selected.

`arcmsr_attr.o` likely provides sysfs or attribute support, while `arcmsr_hba.o` likely provides the core host bus adapter implementation, but this report does not inspect those files because they are outside the listed source set.

## Risks

The build is all-or-nothing: omitting either object from `arcmsr-objs` would drop part of the driver at link time. A mismatch with source filenames or Kconfig symbol names would make the driver fail to build or never be selected.

Because this is a tiny kbuild file, most behavioral risk lives in the component C files rather than here.

## Test and Build Signals

Build signals are straightforward: with `CONFIG_SCSI_ARCMSR=m`, kbuild should produce `arcmsr.ko`; with `CONFIG_SCSI_ARCMSR=y`, it should link the driver into the kernel; with the symbol unset, no ARCMSR object should be built.

A successful build also confirms that `arcmsr_attr.o` and `arcmsr_hba.o` resolve their cross-file symbols when linked as `arcmsr.o`.

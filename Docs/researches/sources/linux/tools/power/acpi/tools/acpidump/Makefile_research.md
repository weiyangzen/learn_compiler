# Research: sources/linux/tools/power/acpi/tools/acpidump/Makefile

## Purpose

This Makefile builds the ACPICA-based `acpidump` utility and wires in common ACPICA source files used by the Linux table dumping backend.

## Important APIs and Data Structures

It defines `TOOL = acpidump`, local objects `apdump.o`, `apfiles.o`, and `apmain.o`, and common objects including `oslinuxtbl.o`, `osunixdir.o`, `osunixmap.o`, `osunixxf.o`, `cmfsize.o`, and `getopt.o`. It also adds ACPICA components such as `tbprint.o`, `tbxfroot.o`, `utbuffer.o`, and checksum/name helpers.

## Control Flow

The Makefile includes shared configuration, extends include paths to common and OS-specific service-layer directories, constructs `vpath` lookup paths, and delegates actual compile/link/install behavior to `Makefile.rules`.

## Dependencies

It depends on ACPICA source directories under the kernel tree, common ACPI tool sources, Linux OS service-layer files, and shared ACPI make infrastructure.

## Integration Points

This is the build glue that joins acpidump frontend logic with ACPICA table parsing and Linux table acquisition.

## Risks

The broad `vpath` and object list must stay synchronized with ACPICA source layout. Missing ACPICA objects may compile successfully until link time exposes unresolved references.

## Test and Build Signals

Signals include a linked `acpidump` binary, successful `acpidump -h`, and runtime dumping by file, name, address, and all-table modes.

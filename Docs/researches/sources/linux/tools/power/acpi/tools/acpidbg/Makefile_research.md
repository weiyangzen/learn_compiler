# Research: sources/linux/tools/power/acpi/tools/acpidbg/Makefile

## Purpose

This Makefile builds the `acpidbg` userspace frontend for the kernel ACPI AML debugger interface.

## Important APIs and Data Structures

It sets `TOOL = acpidbg`, defines `TOOL_OBJS = acpidbg.o`, includes `Makefile.config`, adds `-DACPI_APPLICATION`, appends the pthread linker flag, and includes `Makefile.rules`.

## Control Flow

The common rules compile `acpidbg.c` into the per-tool object directory, link `$(OUTPUT)acpidbg`, optionally strip it, and provide inherited clean/install/uninstall targets.

## Dependencies

It depends on the shared ACPI tool make config/rules, ACPICA headers, pthread linkage, and the local `acpidbg.c` source.

## Integration Points

The file plugs the acpidbg source into the shared ACPI tools build from the top-level `tools/power/acpi/Makefile`.

## Risks

If `PTHREAD_LIBS` is unavailable or the copied kernel headers do not include the needed circular buffer definitions, the tool will fail to link or compile.

## Test and Build Signals

Signals include `make acpidbg` producing `acpidbg`, and install placing the binary under the configured `sbindir`.

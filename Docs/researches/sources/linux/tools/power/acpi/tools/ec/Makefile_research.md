# Research: sources/linux/tools/power/acpi/tools/ec/Makefile

## Purpose

This Makefile builds the ACPI embedded controller access utility `ec`.

## Important APIs and Data Structures

It sets `TOOL = ec`, `TOOL_OBJS = ec_access.o`, includes shared ACPI tool config, and then includes common ACPI build rules.

## Control Flow

The inherited rules compile `ec_access.c`, link `$(OUTPUT)ec`, optionally strip it, and expose common clean/install/uninstall targets.

## Dependencies

It depends on `Makefile.config`, `Makefile.rules`, and the local `ec_access.c` source.

## Integration Points

The top-level ACPI tools Makefile descends into this directory for `ec`, `ec_clean`, `ec_install`, and `ec_uninstall` operations.

## Risks

The tool itself uses Linux debugfs paths, so a successful build does not imply the runtime interface is available.

## Test and Build Signals

Signals include successful `make ec`, object creation under `$(OUTPUT)tools/ec/`, and install placing the `ec` binary under `sbindir`.

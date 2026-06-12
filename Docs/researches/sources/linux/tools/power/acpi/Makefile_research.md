# Research: sources/linux/tools/power/acpi/Makefile

## Purpose

This top-level ACPI tools Makefile orchestrates building, cleaning, installing, and uninstalling the ACPI user tools in the `tools/` subdirectories.

## Important APIs and Data Structures

Its main targets are `all`, `clean`, `install`, and `uninstall`, each expanded into `acpidbg`, `acpidump`, `ec`, and `pfrut` variants. The key interface is the `descend` macro from `../../scripts/Makefile.include`.

## Control Flow

A normal `make` runs `all`, which descends into each tool directory with target `all`. Clean/install/uninstall rewrite the suffix in the target name to select the tool and then descend with the corresponding operation.

## Dependencies

It depends on the kernel tools make include and the tool-local Makefiles under `tools/acpidbg`, `tools/acpidump`, `tools/ec`, and `tools/pfrut`.

## Integration Points

This file is the entry point for packaging or developer builds of the ACPI userspace tools subset.

## Risks

The file is marked `.NOTPARALLEL`, so changing it to parallel execution could expose assumptions in subdirectory builds. Missing tool directories or broken `descend` support fail the entire aggregate target.

## Test and Build Signals

Signals are successful `make`, `make clean`, `make install`, and `make uninstall` from `tools/power/acpi`, with each subtool target reached exactly once.

# Research: sources/linux/drivers/acpi/acpica/utmisc.c

## Purpose
This file collects small ACPICA utility routines that do not fit better elsewhere: PCI root bridge identification, AML-table identification for tool builds, integer-width setup from table revision, package-tree walking, and debug pathname display. It acts as glue between generic object helpers and namespace/debug support.

## Important APIs/Data Structures
Important entry points are `acpi_ut_is_pci_root_bridge()`, `acpi_ut_set_integer_width()`, `acpi_ut_create_update_state_and_push()`, and `acpi_ut_walk_package_tree()`. The package walk relies on `union acpi_generic_state` package states and a caller-supplied `acpi_pkg_callback` to process simple objects versus nested packages.

## Control Flow
The simple helpers are straight-line tests or global assignments. The complex path is `acpi_ut_walk_package_tree()`, which performs an explicit depth-first traversal using package state objects instead of recursion: it creates an initial package state, visits each element, calls the callback with either `ACPI_COPY_TYPE_SIMPLE` or `ACPI_COPY_TYPE_PACKAGE`, pushes/pops nested states as it descends, and unwinds when each package count is exhausted.

## Dependencies
This code depends on namespace helpers, generic state allocation from `utstate`, and ACPICA global integer-width variables. Debug pathname display additionally depends on `acpi_ns_handle_to_pathname()`, `acpi_ut_get_type_name()`, and `acpi_os_printf()`.

## Integration Points
`acpi_ut_set_integer_width()` affects global integer parsing/execution semantics based on DSDT revision, so it influences number conversion across ACPICA. `acpi_ut_walk_package_tree()` is an internal traversal primitive reused by object-size and package-copy logic, while the root-bridge and AML-table checks feed namespace scanning and tooling code.

## Risks
The package walker is sensitive to correct state-stack maintenance; a callback error or allocation failure must not leak stacked states or mis-advance indices. The integer-width setter mutates global width state, so an incorrect revision interpretation would skew arithmetic, overflow handling, and object conversion across the subsystem.

## Test/Build Signals
`acpi_ut_is_aml_table()` is only present for compiler/execution/debugger style builds, and `acpi_ut_display_init_pathname()` is debug-only. Good signals include correct 32-bit versus 64-bit integer-width selection, successful traversal of nested packages with null/uninitialized entries, and correct identification of PCI root bridge IDs and AML-bearing table signatures.

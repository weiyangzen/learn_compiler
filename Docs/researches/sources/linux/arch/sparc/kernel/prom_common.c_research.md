# Research: sources/linux/arch/sparc/kernel/prom_common.c

## Purpose
This file is the shared OF/PROM support layer for SPARC. It holds shared console-path globals, property helpers, mutable OF-property update logic, PROM next-property compatibility handling, and the top-level device-tree construction routine.

## Important APIs/Data Structures
- Shared globals: `of_console_device`, `of_console_path`, `of_console_options`, `prom_early_allocated`.
- Property helpers: `of_getintprop_default()`, `of_set_property()`, `of_find_in_proplist()`.
- PDT bridge: `prom_common_nextprop()` and the `struct of_pdt_ops prom_sparc_ops`.
- Entry point: `prom_build_devicetree()`.

## Control Flow
`of_getintprop_default()` looks up a property and returns a default unless it is exactly four bytes. `of_set_property()` duplicates the new value, serializes mutation with `of_set_property_mutex` and `devtree_lock`, finds the existing property by name, pushes the update to firmware via `prom_setprop()`, then replaces the in-memory property value and marks it dynamic when successful. `of_find_in_proplist()` scans a NUL-separated property string list. `prom_common_nextprop()` normalizes behavioral differences between SPARC32 and SPARC64 PROM `nextprop` semantics by clearing the buffer and applying `handle_nextprop_quirks()`. `prom_build_devicetree()` passes the SPARC `of_pdt_ops` into `of_pdt_build_devicetree()`, then invokes `of_console_init()` and logs how many early-allocation bytes were consumed.

## Dependencies
- OF core and PDT infrastructure: `linux/of.h`, `linux/of_pdt.h`, `devtree_lock`.
- PROM firmware APIs: `prom_nextprop()`, `prom_setprop()`, `prom_get*` routines.
- `prom.h` for the arch-specific console init contract and allocation counter.

## Integration Points
This is the common glue that lets `prom_32.c` and `prom_64.c` share one tree-building path while keeping their own console and path-formatting implementations. Later boot code depends on `of_console_device`, `of_console_path`, and the fully materialized OF tree produced here.

## Risks
`of_set_property()` assumes the target property already exists and does not create new properties, so callers get `-ENODEV` if they expect insertion behavior. It also updates firmware and in-memory state under mixed locking, which is correct but fragile. The file explicitly acknowledges a procfs update gap after property mutation.

## Test/Build Signals
Exports of `of_console_device`, `of_getintprop_default()`, `of_set_property()`, and `of_find_in_proplist()` are build signals that other SPARC subsystems consume this layer. Runtime signals are successful PROM device-tree creation and the `PROM: Built device tree` info log showing nonzero `prom_early_allocated` usage.

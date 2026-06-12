# Research: sources/linux/include/linux/gpio/machine.h

## Purpose
This header provides machine/platform-data GPIO lookup tables for systems that do not describe GPIO consumers through firmware nodes.

## Important APIs/Data Structures
`enum gpio_lookup_flags` defines active-low, open-drain/source, persistence, and pull configuration flags. `struct gpiod_lookup` maps a chip label or line name plus hardware number or index to a consumer `con_id`. `struct gpiod_lookup_table` groups entries for a device id. Macros `GPIO_LOOKUP_SINGLE`, `GPIO_LOOKUP`, and `GPIO_LOOKUP_IDX` build table entries.

## Control Flow
Board code defines lookup tables and registers them with `gpiod_add_lookup_table()` or `gpiod_add_lookup_tables()`. Consumer calls such as `gpiod_get()` then resolve `con_id` and index through the registered table. Removal unregisters the table.

## Dependencies
The header depends on kernel list types, basic integer types, and `CONFIG_GPIOLIB`; without gpiolib the add/remove helpers compile to no-ops.

## Integration Points
Legacy board files and platform devices use this as a bridge into descriptor-based GPIO APIs. The lookup flags feed the same active-low, open-drain, and pull semantics used by other GPIO consumer paths.

## Risks
Line-name lookup uses the first matching name and names are not globally unique. Static chip hardware numbers must match the provider layout. No-op stubs under `!CONFIG_GPIOLIB` can hide missing runtime GPIO functionality.

## Test/Build Signals
Build signals include `CONFIG_GPIOLIB` enabled and disabled. Runtime signals include successful consumer lookup by device id, correct handling of indexed GPIO arrays, and active-low/open-drain flags applied to descriptors.

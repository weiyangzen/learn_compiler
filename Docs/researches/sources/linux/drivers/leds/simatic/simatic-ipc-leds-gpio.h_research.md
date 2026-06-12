# Research: sources/linux/drivers/leds/simatic/simatic-ipc-leds-gpio.h

## Purpose
This header declares the shared probe/remove API used by SIMATIC IPC GPIO LED wrapper drivers.

## Important APIs/Data Structures
The exported functions are `simatic_ipc_leds_gpio_probe(struct platform_device *pdev, struct gpiod_lookup_table *table, struct gpiod_lookup_table *table_extra)` and `simatic_ipc_leds_gpio_remove(struct platform_device *pdev, struct gpiod_lookup_table *table, struct gpiod_lookup_table *table_extra)`.

## Control Flow
Board-specific modules include this header, pass their lookup tables at probe time, and pass the same tables back at remove time. The implementation in the core file performs platform data validation, lookup-table registration, `leds-gpio` device creation, and cleanup.

## Dependencies
The declarations rely on `struct platform_device` and `struct gpiod_lookup_table` types being visible through included Linux headers in the caller or implementation.

## Integration Points
This header is the compile-time contract between `simatic-ipc-leds-gpio-core.c` and the Apollo Lake, Elkhart Lake, and F7188x wrapper files.

## Risks
The contract requires table lifetime to outlive the probe/remove cycle. Callers must pass consistent table pointers to avoid leaked lookup mappings or invalid removal.

## Test/Build Signals
A successful build of each SIMATIC GPIO wrapper confirms the prototypes match the exported symbols. Modpost should not report unresolved `simatic_ipc_leds_gpio_*` symbols.

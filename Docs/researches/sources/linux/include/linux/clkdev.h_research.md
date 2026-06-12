# Research: sources/linux/include/linux/clkdev.h

## Purpose
This header defines the lookup-table interface that maps device IDs and connection IDs to clock providers for legacy or non-firmware clock lookup.

## Important APIs/Data Structures
`struct clk_lookup` stores a list node, device ID, connection ID, and either a `struct clk *` or `struct clk_hw *`. `CLKDEV_INIT()` initializes a static lookup entry. APIs include `clkdev_add()`, `clkdev_drop()`, `clkdev_create()`, `clkdev_hw_create()`, `clkdev_add_table()`, `clk_add_alias()`, `clk_register_clkdev()`, `clk_hw_register_clkdev()`, and `devm_clk_hw_register_clkdev()`.

## Control Flow
Platform or provider code creates lookup entries and adds them to the clkdev table. Later `clk_get()` can match a consumer by device ID and connection ID and return the associated clock.

## Dependencies
The header depends on `struct list_head`, fixed-size device/connection ID strings, `struct clk`, `struct clk_hw`, `struct device`, and table-size types.

## Integration Points
It bridges old board files and platform data with the common clock framework, especially where device tree or ACPI lookup is not used.

## Risks
Device ID and connection ID strings are bounded and must match consumers exactly. Stale lookup entries can point at unregistered clocks if lifetime is not managed. Mixing `clk` and `clk_hw` entries must match the helper used.

## Test/Build Signals
Build signals include successful registration helper linkage. Runtime signals include `clk_get()` finding expected aliases and managed clkdev entries disappearing on device teardown.

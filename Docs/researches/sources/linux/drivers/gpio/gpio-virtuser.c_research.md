# Research: sources/linux/drivers/gpio/gpio-virtuser.c

## Purpose

This file implements a virtual GPIO consumer module used to exercise and expose GPIO consumer paths through debugfs and configfs. It is not a GPIO provider. Instead, it lets users create virtual consumer devices, attach lookup-table entries, acquire GPIO descriptors from firmware or machine lookup data, then inspect and modify descriptor value, direction, debounce, consumer labels, and interrupt counts through debugfs.

## Important APIs/Data Structures

The debugfs side uses `struct gpio_virtuser_line_data`, `struct gpio_virtuser_line_array_data`, `struct gpio_virtuser_attr_data`, and `struct gpio_virtuser_irq_work_context`. The configfs side uses `struct gpio_virtuser_device`, `struct gpio_virtuser_lookup`, and `struct gpio_virtuser_lookup_entry`. Global state includes `gpio_virtuser_ida` and `gpio_virtuser_dbg_root`. Important functions include value-array helpers, atomic value/direction helpers using `irq_work`, debugfs attribute creation, property scanning, `gpio_virtuser_probe`, configfs attribute stores, lookup-table assembly, and module init/exit.

## Control Flow

Module init creates the debugfs root, registers the platform driver, initializes and registers a configfs subsystem, and cleans up in reverse order on failure or exit. Configfs groups let users create lookup tables and virtual devices, populate lookup entries, then toggle a device's `live` attribute. Activating a device builds software nodes and lookup tables, creates a platform device, and the platform probe requests GPIO descriptors by ID. Probe then creates per-line and line-array debugfs files. Debugfs operations call descriptor APIs directly or schedule `irq_work` to exercise atomic variants.

## Dependencies

The file depends on configfs, debugfs, platform devices, software nodes and firmware properties, gpiolib consumer APIs, GPIO machine lookup tables, IDA allocation, notifier infrastructure, `irq_work`, mutexes, atomic counters, bitmap helpers, and interrupt request APIs. It also uses string parsing helpers for user-provided configfs and debugfs values.

## Integration Points

It binds platform devices compatible with `"gpio-virtuser"` and registers a configfs subsystem named by the module. It integrates with gpiolib as a descriptor consumer, with debugfs as the live control plane for acquired lines, and with GPIO lookup infrastructure so configfs-created devices can be resolved like normal board data.

## Risks

The module intentionally exposes powerful GPIO manipulation from debugfs/configfs, so malformed configuration and lifetime edges are the main concerns. The `live` transition must coordinate platform devices, lookup tables, software nodes, IRQ requests, and debugfs removal. Atomic debugfs paths rely on `irq_work` contexts to avoid sleeping APIs. String parsing, lookup-entry validation, and duplicate IDs are important because user input drives descriptor acquisition.

## Test/Build Signals

Build signals include `module_init(gpio_virtuser_init)`, `module_exit(gpio_virtuser_exit)`, `MODULE_DEVICE_TABLE(of, gpio_virtuser_of_match)`, and `MODULE_DESCRIPTION("Virtual GPIO consumer module")`. Runtime signals are configfs subsystem registration, debugfs root creation, successful activation/deactivation of a configured device, correct debugfs files for individual lines and arrays, interrupt counter increments, and cleanup without stale lookup tables or debugfs dentries.

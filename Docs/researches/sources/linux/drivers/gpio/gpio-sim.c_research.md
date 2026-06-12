# Research: sources/linux/drivers/gpio/gpio-sim.c

## Purpose
`gpio-sim.c` is a configfs-driven GPIO simulator for testing gpiolib consumers and userspace tools. Users create simulated devices, banks, lines, line names, reserved ranges, and GPIO hogs through configfs; activating a device registers a platform device with software nodes, gpiochips, sysfs line controls, and simulated IRQ domains.

## Important APIs/data structures
Runtime GPIO state is `struct gpio_sim_chip`, containing a gpiochip, request/direction/value/pull bitmaps, an `irq_sim` domain, mutex, and per-line sysfs groups. Configfs state is modeled by `struct gpio_sim_device`, `struct gpio_sim_bank`, `struct gpio_sim_line`, and `struct gpio_sim_hog`. The module registers a platform driver named `gpio-sim` and a configfs subsystem named `gpio-sim`.

## Control flow
Module init registers the platform driver, initializes the configfs subsystem, and registers it. Configfs device groups allocate IDs and hold bank lists. Setting a device's `live` attribute true locks dependent configfs items, builds software-node hierarchy from banks/lines/hogs, registers a platform device, waits for binding, and records the platform device. Platform probe iterates child software nodes and calls `gpio_sim_add_bank()`, which allocates bitmap state, creates an irq_sim domain, fills gpiochip callbacks, registers the chip, finds the child device, attaches sysfs callbacks, and creates per-line `value` and `pull` attributes. Pull changes update pull state, may change line value if not actively driven, and may mark simulated IRQs pending on matching edges.

## Dependencies
The simulator depends on configfs, software nodes/property entries, platform devices, gpiolib provider and consumer concepts, GPIO hog parsing, irq_sim, sysfs, IDA allocation, mutexes, bitmaps, and optional debugfs display hooks.

## Integration points
Users interact through `/config/gpio-sim` and per-line sysfs groups under the generated GPIO device. The simulator integrates with normal gpiolib discovery, firmware-node properties such as `ngpios`, `gpio-line-names`, `gpio-reserved-ranges`, and GPIO hogs. IRQ consumers receive mappings through `gpio_sim_to_irq()`.

## Risks
Live devices freeze much of the configfs shape; activation and deactivation must correctly depend and undepend config items. Software-node cleanup must be recursive or stale firmware nodes remain. Pull updates combine external stimulus and IRQ simulation semantics, so request/direction/value maps must stay consistent. Duplicate bank labels are rejected because they interfere with machine hogging. The maximum line count is 1024, and large counts allocate many sysfs groups.

## Test/build signals
Build coverage requires configfs, gpiolib, irq_sim, and platform support. Runtime tests should create devices with multiple banks, custom labels, line names, invalid lines, and hogs; toggle `live`; verify generated `dev_name` and `chip_name`; read/write per-line `pull`; confirm `value` is read-only; exercise GPIO requests, direction changes, get/set multiple, reserved ranges, hog behavior, edge IRQ simulation from pull changes, and cleanup on live disable and module exit.

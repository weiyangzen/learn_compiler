# Research: sources/linux/drivers/gpio/gpio-mockup.c

## Purpose
This driver creates synthetic GPIO chips for testing gpiolib consumers. It supports configurable chip ranges, optional line names, simulated input pulls, output state, direction, software IRQ simulation, and debugfs controls.

## Important APIs/Data Structures
`struct gpio_mockup_chip` stores a gpiochip, per-line `gpio_mockup_line_status`, an IRQ simulation domain, debugfs directory, and mutex. Module parameters `gpio_mockup_ranges` and `gpio_mockup_named_lines` define synthetic chips. `gpio_mockup_dbgfs_private` associates debugfs files with chip/offset pairs.

## Control Flow
`gpio_mockup_init()` validates module parameters, creates the top-level debugfs directory, registers the platform driver, and creates one software-node-backed platform device per configured range. `gpio_mockup_probe()` reads software properties, allocates line state, initializes GPIO callbacks, creates an IRQ simulation domain, registers the gpiochip, creates per-line debugfs files, and registers cleanup actions. GPIO operations update locked per-line state. Debugfs writes apply a pull value and may set simulated IRQ pending state on input lines with matching edge type.

## Dependencies
The driver depends on platform devices, software node properties, debugfs, irq_sim, irq domains, gpiolib, pinconf constants, and module parameter parsing. It matches OF compatible `gpio-mockup` as well as internally created platform devices named `"gpio-mockup"`.

## Integration Points
Consumers see normal gpiochips with optional fixed bases and optional generated line names. `to_irq` creates IRQ mappings in the simulated domain. Debugfs under `/sys/kernel/debug/gpio-mockup/<gpio-device>/<offset>` is the external test control plane for changing input pull values and triggering simulated edges.

## Risks
The module parameter format is strict pairs of base and end/count semantics; invalid odd or oversized arrays fail module init. Debugfs files model pull, not direct output override, so tests must account for requested output lines holding their driven value until free. IRQ mappings are disposed via a devm action to avoid leaks. The driver is test-only and should not be used as a hardware abstraction.

## Test/Build Signals
Build with DEBUGFS, IRQ_SIM, platform devices, and gpiolib. Runtime validation is loading the module with one or more `gpio_mockup_ranges`, observing registered chips, using libgpiod or gpiolib consumers to set/get lines, writing debugfs pulls, and confirming edge events appear for requested input lines.

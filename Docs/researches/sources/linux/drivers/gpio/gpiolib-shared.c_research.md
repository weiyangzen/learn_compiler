# Research: sources/linux/drivers/gpio/gpiolib-shared.c

## Purpose
This file implements shared GPIO support for cases where firmware describes multiple consumers of a single GPIO. It scans firmware nodes, identifies genuinely shared GPIO pins, creates auxiliary proxy devices for each consumer reference, and provides a managed API for proxy drivers to acquire synchronized access to the shared descriptor.

## Important APIs/Data Structures
`struct gpio_shared_entry` represents one shared physical GPIO, keyed by controller firmware node and hardware offset, with a list of consumer references, a mutex, a shared descriptor pointer, and a kref. `struct gpio_shared_ref` represents one consumer reference, including firmware node, `con_id`, flags, auxiliary device, lookup table, and reset-gpio marker. `struct gpio_shared_desc`, declared in the header, is the shared runtime object returned to consumers.

Public functions are `gpiochip_setup_shared()`, `gpio_device_teardown_shared()`, `gpio_shared_add_proxy_lookup()`, and `devm_gpiod_shared_get()`.

## Control Flow
At `postcore_initcall`, `gpio_shared_init()` scans OF nodes, collects GPIO properties with standard names, groups references by controller node and offset, adds reset-gpio proxy references where needed, and drops entries that are not truly shared. During GPIO chip setup, `gpiochip_setup_shared()` marks proxy GPIO chips or, for real provider chips, marks shared lines as requested and creates auxiliary proxy devices for each reference. When a proxy consumer needs a normal lookup entry, `gpio_shared_add_proxy_lookup()` installs a temporary `gpiod_lookup_table` keyed to the proxy device.

Proxy drivers call `devm_gpiod_shared_get()`, which obtains the `gpio_shared_entry` from platform data, lazily creates or reuses `gpio_shared_desc`, holds the underlying GPIO device, initializes either a mutex or spinlock based on sleepability, increments the kref, and registers a devres put action.

## Dependencies
This file depends on OF scanning, fwnode APIs, auxiliary bus, GPIO descriptor and lookup-table internals, IDA allocation, krefs, reset-gpio integration when enabled, and devres. It currently states that only OF-based systems are supported.

## Integration Points
It integrates with GPIO chip registration through `gpiochip_setup_shared()` and teardown through `gpio_device_teardown_shared()`. It integrates with auxiliary drivers by creating `gpiolib.proxy` devices and with normal GPIO lookup by adding machine lookup tables for proxy consumers. Reset-gpio has special handling for dynamically created auxiliary devices.

## Risks
The design relies on a firmware pre-scan and supports mostly standard two-cell OF GPIO bindings; nonstandard bindings and rename quirks are intentionally skipped. Shared lines are pre-requested and marked inaccessible through normal paths, so mistakes in scan grouping can make a line unavailable. Lifetime rules across auxiliary devices, lookup tables, and shared descriptor krefs are subtle. The source snapshot contains an extra brace in the OF translation block, which is a build-risk signal if present in compiled source.

## Test/Build Signals
Build coverage should include `CONFIG_GPIO_SHARED`, `CONFIG_OF`, and `CONFIG_RESET_GPIO`. Runtime validation should check detection of multiple consumers, auxiliary proxy device creation, lookup-table insertion/removal, shared descriptor locking for can-sleep and atomic GPIOs, reset-gpio special cases, and provider teardown removing proxy devices and lookup tables cleanly.

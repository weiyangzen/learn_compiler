# Research: sources/linux/net/rfkill/rfkill-gpio.c

## Purpose
This file implements a generic platform driver that exposes one or two GPIO lines, plus an optional clock, as an rfkill-controlled radio power switch. It supports firmware-described devices through device properties, OF, and selected ACPI IDs.

## Important APIs and Data Structures
- `struct rfkill_gpio_data` stores the rfkill name/type, reset and shutdown GPIO descriptors, rfkill core object, optional clock, and clock-enabled state.
- `rfkill_gpio_set_power()` is the `rfkill_ops.set_block` callback.
- `rfkill_gpio_probe()` reads firmware properties, obtains resources, initializes GPIO outputs, allocates/registers the rfkill device, and stores driver data.
- `rfkill_gpio_remove()` unregisters and destroys the rfkill object.
- ACPI, OF, and DMI match tables shape platform binding behavior.

## Control Flow
Probe first rejects systems in the DMI deny table, allocates managed state, chooses property names based on OF vs non-OF firmware, reads name and radio type, and maps ACPI GPIO descriptors when appropriate. It obtains an optional clock, optional `reset` and `shutdown` GPIOs, requires at least one GPIO, drives GPIOs to an initial output value, allocates an rfkill device with `rfkill_gpio_ops`, optionally marks it default-blocked from firmware, registers it, and stores platform data.

When rfkill core changes software block state, `rfkill_gpio_set_power()` enables the clock before unblocking, drives shutdown and reset GPIOs to `!blocked`, disables the clock when blocking, and updates `clk_enabled`.

## Dependencies
The file depends on rfkill core APIs, platform driver APIs, device properties, GPIO consumer APIs, optional clocks, ACPI/OF matching, and DMI matching.

## Integration Points
The driver is built through `CONFIG_RFKILL_GPIO` and registers as platform driver `rfkill_gpio`. It consumes rfkill core exported functions from `core.c` and appears to userspace as a normal rfkill device after `rfkill_register()`.

## Risks
GPIO optional APIs may return NULL; the code requires at least one GPIO but calls direction/value helpers on both descriptors, so behavior depends on helper tolerance for NULL descriptors. Firmware property differences between OF (`label`, `radio-type`) and non-OF (`name`, `type`) must be correct. The DMI deny table exists to avoid firmware bugs. Clock state tracking must match successful `clk_enable()` and `clk_disable()` calls.

## Test and Build Signals
Build signals include `CONFIG_GPIOLIB` or `COMPILE_TEST`, OF and ACPI match table compilation, and rfkill core linkage. Runtime signals include platform probe success, GPIO output changes on rfkill block/unblock, optional clock enable/disable, default-blocked behavior, and removal unregistering the rfkill device cleanly.

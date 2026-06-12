# Research: sources/linux/drivers/hid/intel-thc-hid/intel-thc/intel-thc-wot.c

## Purpose
`intel-thc-wot.c` configures and tears down Intel THC wake-on-touch support using ACPI GPIO resources. It is intentionally non-fatal: wake-on-touch setup failures are logged as warnings and do not block normal THC operation.

## Important APIs/Data Structures
The file exports `thc_wot_config()` and `thc_wot_unconfig()` in the `INTEL_THC` namespace. It uses `struct thc_wot` embedded in `struct thc_device` to store the wake GPIO IRQ and wakeability flag. ACPI GPIO lookup is driven by a caller-provided `struct acpi_gpio_mapping`, with the logical name `"wake-on-touch"`.

## Control Flow
`thc_wot_config()` validates the THC device and ACPI companion, adds the driver GPIO mapping, retrieves the wake GPIO IRQ with wakeability metadata, checks that the resource exists and is wakeable, enables device wakeup, and registers the IRQ as a dedicated wake IRQ. If setting the wake IRQ fails, it disables device wakeup again. `thc_wot_unconfig()` checks for an ACPI companion, disables device wakeup when a wakeable GPIO was configured, clears the wake IRQ, and removes the ACPI GPIO mapping when an IRQ was found.

## Dependencies
The file depends on ACPI device helpers and PM wake IRQ helpers. It includes `intel-thc-dev.h` for `struct thc_device` and `intel-thc-wot.h` for the wake-on-touch contract.

## Integration Points
THC platform or transport code can call `thc_wot_config()` after creating the THC device and providing the ACPI GPIO mapping needed for devices whose firmware exposes only `_CRS` `GpioInt()` resources. Teardown should call `thc_wot_unconfig()` during device removal or wake feature shutdown.

## Risks
Wake support silently degrades to normal operation on missing ACPI companion, missing mapping, non-wakeable GPIO, or wake IRQ registration failure. `acpi_dev_remove_driver_gpios()` only runs when `gpio_irq > 0`; if mapping was added but later lookup failed, teardown relies on whether unconfig is called with that state. The code assumes one `"wake-on-touch"` GPIO at index 0.

## Test/Build Signals
Build requires ACPI and PM wake IRQ APIs. Runtime signals are warning messages for failed GPIO mapping, missing wake GPIO, non-wakeable GPIO, failed device wakeup init, or failed wake IRQ registration. Hardware tests should verify suspend wake from touch and cleanup on driver removal.

# Research: sources/linux/drivers/hid/intel-thc-hid/intel-thc/intel-thc-wot.h

## Purpose
`intel-thc-wot.h` declares the wake-on-touch support interface and the small state structure embedded by Intel THC devices.

## Important APIs/Data Structures
`struct thc_wot` stores `gpio_irq`, the ACPI-derived wake GPIO interrupt number, and `gpio_irq_wakeable`, indicating whether that interrupt can be used for wake. The header forward-declares `struct thc_device` and declares `thc_wot_config()` and `thc_wot_unconfig()`.

## Control Flow
The expected flow is configure during THC device setup after an ACPI GPIO mapping is known, then unconfigure during teardown. The implementation handles null devices and absent ACPI companions as no-ops.

## Dependencies
The header includes Linux type definitions and GPIO consumer declarations. The `thc_wot_config()` signature references `struct acpi_gpio_mapping`, which is supplied by ACPI GPIO headers included by implementation users.

## Integration Points
`struct thc_wot` is embedded in `struct thc_device` from `intel-thc-dev.h`. The functions are exported from `intel-thc-wot.c` for Intel THC module users that need ACPI wake GPIO setup.

## Risks
The structure only records one IRQ and one wakeability flag, so it does not model multiple wake sources. Callers need to provide the correct ACPI GPIO mapping; this header cannot enforce the `"wake-on-touch"` naming convention used by the implementation.

## Test/Build Signals
Compile checks should confirm the declaration is visible to both `intel-thc-dev.h` and wake-on-touch users. Runtime validation comes from `intel-thc-wot.c`: successful dedicated wake IRQ registration and wake-from-suspend behavior.

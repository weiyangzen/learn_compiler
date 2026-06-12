# Research: sources/linux/drivers/platform/x86/x86-android-tablets/acer.c

## Purpose
Provides board descriptors and fixup data for Acer x86 Android tablets with broken or incomplete DSDT descriptions.

## Important APIs/Data Structures
Defines software nodes, property arrays, I2C client descriptors, platform device descriptors, module preload lists, and exported `x86_dev_info` objects for Acer Iconia One 8 A1-840 and Acer Iconia One 7 B1-750. Notable devices include BQ24297/BQ24190 charger, MPU6515 sensor, FT5416/Novatek touchscreens, BMA250E accelerometer, Intel INT3496 USB ID handling, and a Dollar Cove TI PMIC battery child fixup.

## Control Flow
The core driver selects these descriptors through `dmi.c`. For A1-840, a board-specific init function finds the `chtdc_ti_battery` platform device, creates a software node with battery/fuel-gauge properties, and attaches it; the exit handler removes the software node and drops the device reference. The rest of the descriptors are consumed by core instantiation loops.

## Dependencies
Depends on GPIO property/software-node APIs, platform devices, shared battery/power-supply info, Bay Trail GPIO chip software nodes, and x86 Android tablet core data structures.

## Integration Points
Integrates with charger, fuel-gauge, touchscreen, sensor, and USB-ID drivers by creating missing firmware properties and devices. DMI entries in `dmi.c` point to `acer_a1_840_info` and `acer_b1_750_info`.

## Risks
GPIO numbers, IRQ polarity/trigger settings, adapter paths, and battery properties are board-specific. The A1-840 exit path intentionally leaks the created fwnode to avoid dangling duplicated strings in another driver, which is subtle and should not be "cleaned up" without understanding that dependency.

## Test/Build Signals
Build validates references to shared nodes and core structs. Runtime signals include successful DMI match, deferred probing until `chtdc_ti_battery` exists, instantiated I2C clients on expected ACPI adapters, INT3496 platform device creation, and working charger/touch/sensor devices.

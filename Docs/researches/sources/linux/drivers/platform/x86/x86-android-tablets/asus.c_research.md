# Research: sources/linux/drivers/platform/x86/x86-android-tablets/asus.c

## Purpose
Provides board descriptors for Asus ME176C and TF103C x86 Android tablets, supplying missing device, GPIO, battery, lid switch, touchscreen, charger, fuel-gauge, sensor, and serdev metadata.

## Important APIs/Data Structures
Defines shared INT3496 platform-device properties, gpio-keys lid software nodes, accelerometer mount matrices, charger/fuel-gauge software nodes, touchscreen software nodes, I2C client arrays, ME176C serdev info for Bluetooth, and exported `asus_me176c_info` and `asus_tf103c_info` descriptors.

## Control Flow
DMI matching selects one of the exported descriptors. The core driver registers software nodes, instantiates I2C clients on ACPI I2C paths, optionally instantiates the ME176C serdev child, registers the INT3496 platform device, and creates a gpio-keys lid-switch platform device from the software-node group.

## Dependencies
Depends on GPIO machine/property APIs, input event constants for `SW_LID`, platform devices, shared battery/power-supply nodes, Bay Trail GPIO chip nodes, and core x86 Android tablet descriptor types.

## Integration Points
Integrates with bq24190 charger, ug3105 fuel gauge, ak09911 compass, kxtj21009 accelerometer, Goodix or Atmel touchscreen drivers, gpio-keys, Intel INT3496, and serdev/Bluetooth enumeration.

## Risks
The ME176C and TF103C share several structures but differ in battery chemistry, touchscreen type, accelerometer matrix, IRQ metadata, and serdev requirements. Incorrect software-node properties or GPIO polarity can leave power, touch, or lid handling broken.

## Test/Build Signals
Build checks descriptor references. Runtime signals include module preloading for charger support, expected I2C client creation, lid-switch events, correct accelerometer orientation, charger/fuel-gauge linkage through `supplied-from`, and touchscreen binding.

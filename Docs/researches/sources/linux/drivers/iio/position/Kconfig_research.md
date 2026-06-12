# Research: sources/linux/drivers/iio/position/Kconfig

## Purpose
Defines Kconfig options for linear/angular position IIO drivers.

## Important APIs/Data Structures
`CONFIG_IQS624_POS` enables the Azoteq IQS624/625 angular position driver and depends on `MFD_IQS62X || COMPILE_TEST`. `CONFIG_HID_SENSOR_CUSTOM_INTEL_HINGE` enables Intel custom HID hinge support and selects IIO/HID buffer/trigger dependencies.

## Control Flow
No runtime flow. Options appear under "Linear and angular position sensors".

## Dependencies
IQS624 depends on the IQS62X MFD core or compile-test. Intel hinge depends on HID sensor hub and selects `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `HID_SENSOR_IIO_COMMON`, and `HID_SENSOR_IIO_TRIGGER`.

## Integration Points
The local Makefile maps these symbols to `iqs624-pos.o` and `hid-sensor-custom-intel-hinge.o`.

## Risks
The help text says "hinge angel", a typo only in documentation. Module name text for the HID hinge says `hid-sensor-custom-hinge`, while the Makefile object includes `intel`.

## Test/Build Signals
Build each option as module and verify expected object/module names from the Makefile.

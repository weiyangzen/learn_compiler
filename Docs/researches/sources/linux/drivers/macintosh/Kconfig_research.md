# Research: sources/linux/drivers/macintosh/Kconfig

## Purpose
This Kconfig file defines the Macintosh device-driver menu and selects support for Apple Desktop Bus controllers, PowerMac platform devices, thermal/fan infrastructure, LEDs/backlight, input helpers, and Apple Motion Sensor variants.

## Important APIs/Data Structures
The top-level symbol is `MACINTOSH_DRIVERS`, gated by `PPC || MAC || X86` and defaulting on for classic Mac and PowerMac platforms. Major child symbols in this subset include `ADB`, `ADB_IOP`, `INPUT_ADBHID`, and `SENSORS_AMS` with `SENSORS_AMS_PMU` and `SENSORS_AMS_I2C`.

## Control Flow
When `MACINTOSH_DRIVERS` is disabled, all options in this menu are skipped. Enabling platform features selects or depends on architecture, input, I2C, PMU, LED, backlight, and RTC infrastructure. AMS variant choices are nested under `SENSORS_AMS`.

## Dependencies
ADB depends on classic Mac or 32-bit PowerMac. ADB_IOP depends on `ADB && MAC`. ADBHID depends on `ADB && INPUT=y`. AMS depends on 32-bit PowerMac, input, and either PMU and/or I2C availability; its PMU and I2C variants depend on the corresponding transport support.

## Integration Points
This file drives `drivers/macintosh/Makefile`, enabling the ADB core, ADB transports, ADB HID input adapter, and the AMS subdirectory. It also selects LED/backlight and RTC support for other Macintosh drivers outside this work item.

## Risks
Many symbols are architecture-specific and can be invisible outside the intended platform. Some options are bool rather than tristate because they integrate with early platform or input paths. AMS dependencies are complex and can produce only one available transport depending on I2C and PMU configuration.

## Test/Build Signals
Build signals are generated `CONFIG_ADB`, `CONFIG_ADB_IOP`, `CONFIG_INPUT_ADBHID`, `CONFIG_SENSORS_AMS`, `CONFIG_SENSORS_AMS_PMU`, and `CONFIG_SENSORS_AMS_I2C` symbols, plus corresponding object selection in the Macintosh Makefile.

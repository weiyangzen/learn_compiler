# Research: sources/linux/include/linux/mfd/gsc.h

## Purpose
This header defines common register addresses and state for the Gateworks System Controller MFD. It covers the controller's I2C device addresses, basic control/status registers, IRQ bits, and regmap access callbacks.

## Important APIs/Data Structures
Device address macros identify miscellaneous control, update, GPIO, hardware monitor, EEPROM, and RTC endpoints. Register offsets include control, time, IRQ status/enable, firmware CRC/version, and write protect. `struct gsc_dev` stores device pointers, primary and hwmon I2C clients, regmap, firmware version, and CRC. APIs are `gsc_read` and `gsc_write`.

## Control Flow
The parent driver binds to the primary I2C address, creates regmaps and child devices, and uses the read/write callbacks for register access. Child drivers use the shared regmap or associated I2C clients for RTC, hwmon, watchdog, GPIO, and EEPROM functions.

## Dependencies
The header includes regmap declarations and relies on I2C and device types from users or implementation files.

## Integration Points
It integrates Gateworks board management functions with Linux MFD children, especially hwmon and RTC. IRQ bit definitions support interrupt-controller behavior for pushbutton, tamper, GPIO, watchdog, and EEPROM write-protect events.

## Risks
Multiple I2C addresses represent one logical controller, so misbinding child clients can target the wrong function. IRQ bits are numeric bit positions, not masks, and must be wrapped with `BIT()` by users.

## Test/Build Signals
Compile signals are GSC child drivers resolving common definitions. Runtime signals include readable firmware version/CRC, correctly routed IRQs, and separate hwmon/RTC clients probing successfully.

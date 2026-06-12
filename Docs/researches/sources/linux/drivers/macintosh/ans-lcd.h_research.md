# Research: sources/linux/drivers/macintosh/ans-lcd.h

## Purpose
`ans-lcd.h` defines the private ioctl command numbers used by the Apple Network Server LCD driver.

## Important APIs/Data Structures
- `ANSLCD_CLEAR` requests LCD reinitialization and display clear.
- `ANSLCD_SENDCTRL` sends controller command bytes from userspace.
- `ANSLCD_SETSHORTDELAY` and `ANSLCD_SETLONGDELAY` adjust microsecond delays in the driver.
- The include guard `_PPC_ANS_LCD_H` prevents duplicate definitions.

## Control Flow
The header has no executable control flow. Its constants are consumed by `ans-lcd.c` inside `anslcd_ioctl()`.

## Dependencies
There are no external header dependencies beyond the preprocessor. The values are simple integer command IDs, not `_IO*()` encoded ioctl numbers.

## Integration Points
This file is the shared command contract between `/dev/anslcd` users and the driver implementation. Any userspace tool issuing these ioctls must use the same numeric values.

## Risks
The command values are not namespaced with Linux ioctl encoding, so collisions are possible if exposed through generic tooling. The header does not describe argument shape or privilege requirements; those are only enforced in `ans-lcd.c`.

## Test/Build Signals
Build signal is successful inclusion by `ans-lcd.c`. Runtime validation comes from matching ioctl behavior for clear, command-send, and delay-setting paths.

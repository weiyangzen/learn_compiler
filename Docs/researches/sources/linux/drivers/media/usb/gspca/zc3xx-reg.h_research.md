# Research: sources/linux/drivers/media/usb/gspca/zc3xx-reg.h

## Purpose

`zc3xx-reg.h` is a register-name header for ZC030x/ZC3xx-style webcam bridge registers. It gives symbolic names to numeric register addresses used by code that programs picture size, streaming state, sensor interface, I2C transactions, windowing, gain, auto exposure, auto white balance, color matrix, gamma, sharpness, dead-pixel handling, and EEPROM access.

The file contains no executable logic. Its value is semantic: it turns raw register numbers into grouped names that document hardware purpose and reduce magic constants in users.

## Important APIs/Data Structures

The entire API is a set of `#define` constants. The constants follow the naming pattern `ZC3XX_R<hex>_<DESCRIPTION>`, where `<hex>` matches the register address and the suffix names the function.

Major groups are system control (`ZC3XX_R000_SYSTEMCONTROL`, `ZC3XX_R001_SYSTEMOPERATING`), picture dimensions (`ZC3XX_R003_FRAMEWIDTHHIGH` through `ZC3XX_R006_FRAMEHEIGHTLOW`), frame retrieval and monitoring, stream/sensor selection, sync and target size, audio status, sensor interface, I2C command/status/read/write registers, sensor window coordinates, maximum sensor size, gain and exposure controls, auto correction windows, auto exposure and auto white balance state, color statistics, RGB color matrix registers, RGB and luminance gamma tables, sharpness registers, dead-pixel mode, and EEPROM configuration/status.

There are no structs, enums, inline helpers, or include guards in this file as provided. It is a plain list of symbolic constants and comments.

## Control Flow

There is no runtime control flow. Including source files use these macros in their own register read/write routines. The macro names encode intended sequencing areas, for example I2C operations would normally combine device address, command, status, set-value, read, and ACK registers, while image setup would use frame size and window registers before streaming.

The only behavioral guidance is in comments, such as the color matrix formula and grouping comments that indicate which registers participate in the same subsystem.

## Dependencies

The header has no include dependencies and imports no kernel types. It depends only on the C preprocessor.

Users of the header depend on the register map matching the ZC030x/ZC3xx bridge hardware. The comment credits register aliases to an older zc0302 driver source, so these names are hardware-documentation artifacts rather than validated by code in this file.

## Integration Points

The integration point is inclusion by ZC3xx-related GSPCA code. Callers are expected to pass these constants to their bridge-specific register access helpers.

The register groups line up with common webcam-driver integration needs: frame dimensions for V4L2 mode setup, I2C registers for sensor subdevice programming, gain/exposure/AWB registers for V4L2 controls, color matrix and gamma registers for image tuning, and EEPROM registers for device configuration discovery.

Because the header does not define access functions, it is transport-agnostic. It can be used with USB control-message helpers, table-driven initialization scripts, or debug dumps as long as the caller knows how to address the bridge.

## Risks

There is no include guard. Multiple inclusion is harmless for identical macro definitions in normal C preprocessing, but it provides no protection against prior conflicting definitions.

The name `COMPABILITY` appears in two macro names, preserving a misspelling. Renaming it for spelling would break users, so callers must use the existing names.

The constants are untyped macros. Accidental use in the wrong register bank or with the wrong bridge variant will compile cleanly and fail only at runtime.

Some comments are uncertain, including `What is this ?` for `ZC3XX_R18D_YTARGET` and `ZC3XX_R18E_RESETLVL`. Those registers should be treated as known addresses with partly understood semantics.

## Test/Build Signals

Build validation is straightforward: any source including this header should compile without macro redefinition warnings and with all referenced register names present.

Runtime validation belongs to the drivers that use it. Useful signals include successful frame-size programming, sensor I2C transactions, V4L2 gain/exposure/AWB control effects, color matrix or gamma updates, and EEPROM reads on supported ZC3xx hardware.

Static checks can compare macro suffix addresses against register table users to catch swapped high/low dimension registers or accidental use of RGB/gamma ranges outside their intended groups.

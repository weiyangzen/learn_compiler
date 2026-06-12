# Research: sources/linux/include/linux/mfd/twl.h

## Purpose
This header is the central shared interface for TWL4030/TWL5031/TWL6030/TWL6032 MFD devices, covering module addressing, I2C access helpers, interrupt offsets, GPIO/keypad/MADC/power registers, power scripts, regulator IDs, and board data.

## Important APIs/data structures
Module ID enums describe shared and chip-family-specific register blocks. Public APIs include `twl_i2c_read/write()`, single-register and 16-bit inline wrappers, revision/type helpers, interrupt mask helpers, SIH setup, script removal, and poweroff. Data structures configure clock, charger, GPIO, MADC, keypad, USB PHY callbacks, power scripts/resources, codec/vibra/audio, and regulator driver callbacks.

## Control flow
The core translates `{module id, offset}` into physical I2C slave/register operations. Board power flow can download scripts made of `twl4030_ins` messages and apply resource remaps. Interrupt flow uses offsets and SIH register definitions.

## Dependencies
It includes basic types and matrix keypad data and references many kernel subsystems through forward or external types: device, USB PHY callbacks, regulator, GPIO, IRQ, audio, and power management.

## Integration points
Nearly every TWL child driver integrates here: GPIO, keypad, MADC, USB, charger, RTC, audio, regulator, and poweroff.

## Risks
The header is intentionally broad; adding private registers here increases coupling. Module IDs are meaningful only to the TWL core, so direct numeric assumptions by clients are risky.

## Test/build signals
Build signals include broad child-driver inclusion without type errors. Runtime signals include correct I2C module translation, interrupt masking, keypad matrix events, GPIO state, power scripts, regulator registration, and board poweroff behavior.

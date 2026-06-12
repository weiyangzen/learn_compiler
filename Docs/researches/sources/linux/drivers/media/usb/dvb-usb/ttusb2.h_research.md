# Research: sources/linux/drivers/media/usb/dvb-usb/ttusb2.h

## Purpose
`ttusb2.h` documents the TTUSB2 control protocol and defines command bytes used by `ttusb2.c`.

## Important APIs/Data Structures
The header has no structures or functions. It defines command constants for DSP firmware download/boot, power, LNB, version queries, DiSEqC, PID/filter operations, DSP version, I2C transfer, and I2C bitrate.

## Control Flow
The comments define the command envelope: host messages use `0xaa <id> <cmd> <len> <data...>` and device replies use `0x55 <id> <cmd> <len> <data...>`. `ttusb2_msg()` in the source implements this flow.

## Dependencies
There are no external includes besides include guards. It is protocol documentation and constants only.

## Integration Points
`ttusb2.c` includes this header for `CMD_POWER`, `CMD_I2C_XFER`, and other command IDs. The constants map DVB USB framework callbacks to the device firmware protocol.

## Risks
The protocol comments are concise and do not describe all response validation or limits; source-side wrappers must enforce buffer sizes. Unused command constants may describe legacy features not exercised by the current property tables.

## Test/Build Signals
Compilation verifies consumers can include the constants. Runtime confirmation comes from valid command envelopes accepted by `ttusb2_msg()` and successful I2C/frontend/stream operations.

# Research: sources/linux/drivers/input/joystick/fsia6b.c

## Purpose
This serio driver decodes FlySky FS-iA6B iBus RC receiver frames and exposes all 14 servo channels as analog input axes. It can also synthesize discrete switch buttons from channel thresholds using the `switch_config` module parameter.

## Important APIs/data structures
`struct ibus_packet` tracks the parser state (`SYNC`, `COLLECT`, `PROCESS`), byte offset, rolling two-byte buffer, and 14 decoded channels. `struct fsia6b` owns the input device, parser packet, and physical path. `fsia6b_axes[]` maps the 14 channels to ABS codes.

## Control flow
`fsia6b_serio_irq()` shifts incoming bytes into `ibuf`, waits for sync word `0x4020`, skips one state for collection, then stores 14 channel values. Once a full frame is collected, it reports all ABS channels and switch buttons based on thresholds below 1100, neutral, or above 1900. `fsia6b_serio_connect()` allocates state, validates `switch_config`, configures axes/buttons, opens serio, and registers input.

## Dependencies
The driver depends on the serio bus with `SERIO_RS232`/`SERIO_FSIA6B`, input core, and module parameters. It assumes the receiver sends 14 little rolling two-byte channel words after the sync sequence.

## Integration points
It registers a `serio_driver` named `fsia6b`. Users normally attach the serial line through the appropriate serio/inputattach path. The input device uses `BUS_RS232`, vendor `SERIO_FSIA6B`, and channel ranges `1000..2000`.

## Risks
`switch_config` is documented as 14 characters but the code indexes it directly without checking string length, so too-short values can read beyond the configured string. There is no checksum validation in this parser. Channel thresholds are fixed and may not match all transmitter calibrations.

## Test/build signals
Build with serio/input support. Runtime validation should include resync after malformed bytes, all 14 ABS axes updating per iBus frame, correct switch button count from `switch_config`, and no input registration when invalid switch characters are provided.

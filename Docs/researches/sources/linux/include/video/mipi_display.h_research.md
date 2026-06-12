# Research: sources/linux/include/video/mipi_display.h

## Purpose
`mipi_display.h` defines common MIPI Display Serial Interface transaction data types, peripheral response types, Display Command Set command numbers, and DCS pixel-format values.

## Important APIs/Data Structures
The first enum lists processor-to-peripheral DSI packet data types such as sync start/end, generic short/long write/read, DCS short/long write/read, null/blanking packets, compressed pixel stream, and packed pixel streams. The second enum lists peripheral-to-processor responses such as acknowledge/error and short/long read responses. The third enum lists DCS commands for reset, sleep, partial/normal mode, inversion, gamma, display on/off, address windows, memory read/write, tearing, pixel format, brightness, power save, and DDB/PPS reads. Pixel format macros define DCS encodings for 3-, 8-, 12-, 16-, 18-, and 24-bit formats.

## Control Flow
DSI host and panel drivers use these constants when constructing packet headers or interpreting response packet types. Panel initialization typically sends DCS commands such as soft reset, sleep exit, pixel format, address windows, and display on. Pixel-stream constants are used when configuring video-mode payload type.

## Dependencies
The header is self-contained and has no type dependencies. It is a shared constants header only.

## Integration Points
It integrates with MIPI DSI host controllers, DSI panel drivers, DCS helper functions, and display mode/pixel-format setup paths. The constants also align with command hooks in display frameworks that transport generic or DCS packets.

## Risks
The constants encode external protocol values, so any local renumbering would break interoperability. Similar command names distinguish DCS and generic traffic; using a DCS command with a generic packet type or vice versa can produce panel-specific failures. Some commands are annotated by DCS version, so older panels may not support newer brightness or CABC operations.

## Test/Build Signals
Build signals are broad because many panel/DSI drivers include this constants header. Runtime signals include successful DSI command transfers, correct response decoding, panel initialization, pixel-format negotiation, and display on/off or brightness commands behaving as expected.

# Research: sources/linux/drivers/input/joystick/grip.c

## Purpose
This gameport driver supports Gravis/Kensington GrIP protocol devices, including GamePad Pro, Blackhawk Digital, Xterminator Digital, and Xterminator DualControl. It can detect and drive up to two devices on one gameport.

## Important APIs/data structures
`struct grip` contains the gameport, two input devices, detected per-slot modes, physical names, and read counters. Static arrays map each mode to supported ABS and button codes. `grip_gpp_read_packet()` handles GamePad Pro packets, while `grip_xt_read_packet()` handles Xterminator-style chunked packets with CRC checks.

## Control flow
`grip_connect()` opens raw gameport mode, probes each slot with both packet readers, selects the mode from packet contents, sets a 20 ms poll handler, allocates/registers input devices, and configures ABS ranges by mode. `grip_poll()` reads each active slot using the appropriate packet format, reports axes/buttons/hats, and syncs. Open/close start and stop gameport polling.

## Dependencies
The driver depends on gameport raw mode, IRQ-disabled timing loops, input core, and fixed Gravis vendor/product mappings. It uses microsecond timing constants for two different GrIP protocols.

## Integration points
It registers a `gameport_driver` named `grip`. Each detected device becomes a `BUS_GAMEPORT` input device under the parent gameport device and shares the same poll handler.

## Risks
Mode detection is based on a small number of packet reads and may misclassify noisy devices. Packet readers use tight timing and local IRQ masking. The driver reports `input_sync()` even after a bad read for a slot, which is harmless but can produce empty syncs during noisy periods.

## Test/build signals
Build with gameport/input support. Runtime validation should check both slots, detected mode names, axis ranges for each mode, CRC failure behavior for Xterminator packets, and polling lifetime through input open/close.

# Research: sources/linux/drivers/input/joystick/gf2k.c

## Purpose
This gameport driver supports Genius Flight 2000 and related Genius digital joysticks. It sends reset/digital trigger sequences, identifies supported models, decodes triplet-packed packets, and reports axes, hats, and buttons.

## Important APIs/data structures
`struct gf2k` stores the gameport, input device, read counters, device ID, packet length, and physical path. Static tables describe device names, axis counts, hat counts, button counts, and packet lengths. `gf2k_get_bits()` extracts arbitrary bit fields from 3-bit packet triplets.

## Control flow
`gf2k_connect()` allocates state/input, opens raw gameport mode, sends reset and digital sequences, reads an ID packet, validates/supports the ID, configures a 20 ms poll handler, initializes input capabilities and ABS ranges, and registers the device. `gf2k_poll()` reads the configured packet length and calls `gf2k_read()` to decode events. Open/close control gameport polling.

## Dependencies
The file depends on gameport raw mode, delay helpers, IRQ-disabled packet sampling, input core, and Genius vendor IDs in gameport definitions.

## Integration points
It registers a `gameport_driver` named `gf2k` and creates a `BUS_GAMEPORT` input device with product equal to the decoded Genius ID. It uses gameport-derived physical paths.

## Risks
The active build path forces `gf2k->id = 6` when `RESET_WORKS` is not defined, bypassing ID verification and narrowing practical support to the Flight2000-style layout. Packet timing and trigger sequences are hardware-sensitive. Axis range calibration depends on one initial packet and may be wrong if the stick is not centered.

## Test/build signals
Build with gameport/input support. Runtime signs are successful raw open, no unsupported ID warning, stable packet reads without increasing `bads`, correct ABS range setup after initial read, and sensible hat/button reports in evtest.

# Research: sources/linux/drivers/video/fbdev/via/via_aux_vt1636.c

## Purpose
This file detects VIA VT1636 LVDS transmitters on an auxiliary I2C bus.

## Important APIs/Data Structures
It exports `via_aux_vt1636_probe()` and registers a `struct via_aux_drv` named `"VT1636 LVDS Transmitter"` after matching four ID bytes `{0x06, 0x11, 0x45, 0x33}`.

## Control Flow
The probe reads four bytes from register `0x00` at address `0x40`. If the ID matches, it logs discovery and adds the aux driver to the bus list.

## Dependencies
It depends on `via_aux.h`, `via_aux_read()`, `via_aux_add()`, and `memcmp()`.

## Integration Points
`via_aux.c` calls this during generic bus discovery. The main LCD control path in `lcd.c` and `vt1636.c` also performs direct VT1636 identification and programming, so this file is discovery-only.

## Risks
Detection duplication can lead to cases where aux probing sees a VT1636 but LCD global state is not updated, or vice versa. The address is fixed at `0x40`.

## Test/Build Signals
Build checks the public symbol. Runtime validation should ensure both aux discovery and LCD transmitter identification agree on hardware where VT1636 is present.

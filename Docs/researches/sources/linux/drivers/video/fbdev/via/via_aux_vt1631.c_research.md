# Research: sources/linux/drivers/video/fbdev/via/via_aux_vt1631.c

## Purpose
This file detects VIA VT1631 LVDS transmitters on auxiliary I2C buses.

## Important APIs/Data Structures
It exports `via_aux_vt1631_probe()` and uses a temporary `struct via_aux_drv` named `"VT1631 LVDS Transmitter"`. Detection compares four ID bytes `{0x06, 0x11, 0x91, 0x31}`.

## Control Flow
The probe reads four bytes from register `0x00` at address `0x38`. An exact match logs discovery and registers the aux driver.

## Dependencies
It depends on `via_aux.h`, `via_aux_read()`, `via_aux_add()`, and `memcmp()`.

## Integration Points
`via_aux.c` probes this after VT1632/VT1636. Separately, `lcd.c` has older direct VT1631 detection using `VT1631_DEVICE_ID_REG`, so this aux probe is part of generic bus discovery rather than the main LCD setup path.

## Risks
This file does not configure LVDS output; detection and the older LCD-specific detection path can diverge. Address is fixed at `0x38`.

## Test/Build Signals
Build validates the public probe symbol. Runtime tests should compare aux detection logs with LCD transmitter selection on VT1631 hardware.

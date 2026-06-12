# Research: sources/linux/drivers/video/fbdev/via/via_aux_edid.c

## Purpose
`via_aux_edid.c` implements a generic EDID aux driver for displays connected to VIA I2C buses. It parses EDID and exposes the first detailed timing as a preferred mode.

## Important APIs/Data Structures
Key functions are private `query_edid()`, `get_preferred_mode()`, `cleanup()`, and public `via_aux_edid_probe()`. Driver private data is `struct fb_monspecs`, populated by `fb_edid_to_monspecs()`.

## Control Flow
Probe constructs an EDID driver at address `0x50`, queries EDID once, and always registers the driver because EDID devices may appear or disappear later. Query reads `EDID_LENGTH` bytes from register `0x00`, parses monitor specs, and stores valid specs or frees invalid data. Preferred-mode lookup returns the first mode flagged both first and detailed when EDID metadata says the first detailed timing is preferred.

## Dependencies
It depends on Linux fbdev EDID helpers, `via_aux.h`, and the sibling `../edid.h` for `EDID_LENGTH`.

## Integration Points
`viafbdev.c` obtains default modes via `via_aux_get_preferred_mode()` on CRT/DVP buses. `via_aux_free()` calls the cleanup hook to destroy the allocated mode database.

## Risks
EDID is queried only at probe time in this file, despite comments about dynamic devices. Invalid EDID silently leaves the driver registered with no mode. Cleanup destroys the mode database but relies on outer code to free `drv->data`.

## Test/Build Signals
Build needs fb EDID helpers. Runtime tests should use valid, invalid, and absent EDID displays and confirm default mode selection and cleanup without leaks.

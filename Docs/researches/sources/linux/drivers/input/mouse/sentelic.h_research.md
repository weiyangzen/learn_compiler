# Research: sources/linux/drivers/input/mouse/sentelic.h

## Purpose

`sentelic.h` defines Sentelic Finger Sensing Pad register addresses, bit masks, packet type constants, hardware revision IDs, private driver state, and psmouse-facing function declarations.

## Important APIs/Data Structures

- Register constants cover device identity/version, page control, system control, on-pad click/scroll, absolute output, and serial number pages.
- Packet constants define normal, absolute, notify, and normal-with-on-pad-click packet classes plus bit meanings for byte 0.
- Hardware revision constants identify STL3888 revisions from A4 through E0.
- `struct fsp_data` stores hardware version/revision, button mode, flags, scroll settings, last sysfs register query, and last multitouch finger.
- Public declarations: `fsp_detect()` and `fsp_init()`.

## Control Flow

The header has no executable flow. `sentelic.c` uses the constants to select register command sequences, configure hardware features, classify packets, and report input capabilities based on `struct fsp_data`.

## Dependencies

Within `__KERNEL__`, the header refers to `struct psmouse`, `bool`, and `BIT()` macros from kernel context. It is designed for kernel driver inclusion only.

## Integration Points

`psmouse-base.c` includes this header for the `PSMOUSE_FSP` protocol entry. `sentelic.c` includes it for all device-specific register and packet definitions. Sysfs flags use `FSPDRV_FLAG_EN_OPC` from the private state definition.

## Risks

Register constants encode undocumented hardware behavior; changing them can break detection, mode setup, or sysfs access. Packet bit masks are used in low-level input reporting, so mistakes can invert buttons or misclassify multitouch packets. Hardware revision boundaries control relative versus absolute mode in the implementation.

## Test/Build Signals

Compile with `CONFIG_MOUSE_PS2_SENTELIC` and validate that `sentelic.c` consumes every expected constant. Runtime signals are successful device ID/version reads, correct feature setup for old and new revisions, and sane packet decoding.

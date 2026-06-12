# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clc37a.h

## Purpose
`clc37a.h` defines a small NVC37A cursor-related display class interface. It provides an update method and methods for programming cursor hot-spot output points.

## Important APIs/data structures
The file exposes `NVC37A_UPDATE` at offset `0x200` and `NVC37A_SET_CURSOR_HOT_SPOT_POINT_OUT(b)` with a four-byte stride. The point payload packs X in bits 15:0 and Y in bits 31:16.

There are no structs or functions; the header is a compact method-map definition.

## Control flow
There is no executable control flow. A user writes one or more hot-spot point methods indexed by `b`, then writes `NVC37A_UPDATE` to latch the new cursor-related state according to the display engine's method semantics.

## Dependencies
The header has no includes and is guarded by `_clc37a__h_`. It depends on the display push-buffer mechanism and on callers knowing which `b` index maps to the cursor/output instance being programmed.

## Integration points
The integration surface is cursor positioning or cursor state update code for NVC37A-class display hardware. It is likely paired with other display class headers that define cursor image memory and per-head state, while this file only contributes hot-spot output coordinates and update.

## Risks
Incorrect index selection can update the wrong cursor/output slot. X/Y packing mistakes can swap axes or truncate coordinates. Because the header contains no bounds or type checks, invalid hot-spot values are not rejected at compile time.

## Test/build signals
Build validation is successful inclusion and macro use. Runtime validation should move cursors with nonzero hot spots and verify that update writes latch the expected point without disturbing other cursor slots.

# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_tcon_dclk.h

## Purpose
This header declares the TCON channel 0 dot-clock creation and teardown APIs.

## Important APIs/Data Structures
- `sun4i_dclk_create(struct device *dev, struct sun4i_tcon *tcon)` registers the DCLK provider.
- `sun4i_dclk_free(struct sun4i_tcon *tcon)` unregisters it.

## Control Flow
The header contains no runtime flow. It defines the lifecycle API used by TCON bind/unbind.

## Dependencies
It forward-declares `struct sun4i_tcon` and expects Linux `struct device` to be visible to callers.

## Integration Points
`sun4i_tcon.c` includes this header and calls the functions for TCONs with channel 0 support. RGB/LVDS/DSI timing paths then use `tcon->dclk`.

## Risks
The API assumes create/free are paired by TCON lifecycle. Calling free without a successful create would unregister an invalid clock pointer.

## Test/Build Signals
Build signal is successful TCON/DCLK linkage. Runtime coverage comes from channel 0 TCON bind/unbind and clock operations used during mode validation and enable.

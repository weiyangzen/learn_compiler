# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_lut.c

## Purpose
This file implements the VSP1 1D look-up table entity. It exposes a 256-entry table control and attaches table updates to display lists.

## Important APIs/data structures
`V4L2_CID_VSP1_LUT_TABLE` is a custom U32 array control with 256 entries. `vsp1_lut_create()` creates a two-pad LUT entity with ARGB/AHSV/AYUV media-bus support and a body pool for table updates. `lut->lut` stores a pending table display-list body.

## Control flow
Control writes allocate a body, fill `VI6_LUT_TABLE + 4*i` entries, swap the body into `lut->lut` under a spinlock, and put the previous local reference. Stream configuration enables the LUT. Frame configuration consumes any pending table body, adds it to the current display list, and releases the local reference.

## Dependencies
It depends on V4L2 custom controls, generic VSP1 pad helpers, display-list body pools, and register definitions.

## Integration points
`vsp1_drv.c` creates the LUT when `VSP1_HAS_LUT` is present. Pipeline display-list construction invokes its configure callbacks.

## Risks
Like CLU, `lut_s_ctrl()` ignores allocation errors from `lut_set_table()`. The body pool size assumes three outstanding table bodies are enough for current queued/pending update behavior.

## Test/build signals
Signals include LUT subdev/control creation, successful 256-entry control writes, no body pool leaks on destroy, and visible LUT effect during streaming.

# Research: sources/linux/drivers/gpu/drm/mcde/mcde_display_regs.h

## Purpose
This header is the MCDE display-engine register map used by the display pipeline and clock-divider code. It defines offsets, bit masks, shifts, and enumerated field values for interrupts, external sources, overlays, channels, FIFOs, DSI/DPI formatters, and TV/LCD timing registers.

## Important APIs and Data Structures
The file exports preprocessor constants rather than functions. Important groups include pixel-processor interrupt registers (`MCDE_IMSCPP`, `MCDE_RISPP`, `MCDE_MISPP`), external-source address/config/control registers, overlay config/control/compositor fields, channel sync/mux/status fields, FIFO control fields such as `MCDE_CRX0_FLOEN`, clock divider fields such as `MCDE_CRX1_PCD_MASK`, and formatter/timing fields for DSI and DPI setup.

## Control Flow
There is no executable control flow. Runtime control flow is created by C files composing these constants into MMIO reads and writes. `mcde_display.c` uses the register groups in roughly pipeline order: source, overlay, channel, FIFO, formatter, timing, and interrupt enable/clear. `mcde_clk_div.c` uses the FIFO clock-selection and divider fields.

## Dependencies
The header assumes Linux `BIT()` and integer macro support through including C files. It is tightly coupled to the MCDE hardware manual and the driver source files that interpret each field.

## Integration Points
This is the central display-register contract for `mcde_display.c`, `mcde_clk_div.c`, and parts of `mcde_drv.c` through shared MCDE base registers defined in `mcde_drm.h`. Any new display path, overlay, channel, or formatter support will add or consume definitions here.

## Risks
Incorrect offsets, masks, or shifts can silently program the wrong hardware field. Many hardware blocks are only partially exercised by the current driver, so unused constants may lack runtime validation. Some register naming/semantics come from vendor code and comments, making datasheet cross-checking important for new modes.

## Test and Build Signals
Compile success checks macro syntax only. Real validation requires booting MCDE hardware, enabling DSI/DPI paths, observing vblank/TE interrupts, and confirming that output timing and pixel formatting match programmed mode values.

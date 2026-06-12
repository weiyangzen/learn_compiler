# Research: sources/linux/include/video/atmel_lcdc.h

## Purpose
This internal video header defines platform data and register/bit definitions for the Atmel LCD controller framebuffer driver.

## Important APIs/Data Structures
`atmel_lcdfb_pdata` carries wiring mode, guard time, LCD control defaults, callbacks, and power/control fields. Register macros cover DMA frame buffers, DMA control/configuration, LCD control, timing, FIFO, contrast, interrupt, and power-related bits.

## Control Flow
Board or platform code supplies `atmel_lcdfb_pdata`; the driver programs DMA, timing, pixel wiring, interrupts, and power sequencing using the register offsets and masks.

## Dependencies
It includes `<linux/workqueue.h>` and relies on framebuffer/platform code for callback definitions and register I/O.

## Integration Points
It integrates with Atmel framebuffer drivers, board files/device setup, LCD panel power callbacks, and low-level register programming.

## Risks
Register masks are hardware-specific; wrong bit programming can blank the panel or corrupt DMA. Callback lifetime and workqueue interactions must be synchronized with device removal.

## Test/Build Signals
Signals include driver compilation, correct panel mode setup, framebuffer DMA scanout, interrupt behavior, and suspend/resume display recovery.

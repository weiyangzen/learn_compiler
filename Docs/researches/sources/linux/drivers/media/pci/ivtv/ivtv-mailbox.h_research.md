# Research: sources/linux/drivers/media/pci/ivtv/ivtv-mailbox.h

## Purpose
Declares the mailbox API used by ivtv modules to send cx2341x firmware commands and to read mailbox data from IRQ context.

## Important APIs/Data Structures
Defines mailbox indexes `IVTV_MBOX_DMA_END` and `IVTV_MBOX_DMA`. Declares standard array-based calls, varargs calls with optional result return, a cx2341x handler adapter `ivtv_api_func`, non-sleeping data reads, and cache invalidation.

## Control Flow
The header has no executable flow. It separates sleeping command submission functions from `ivtv_api_get_data`, which callers use when firmware already wrote data and sleeping is not allowed.

## Dependencies
Depends on `struct ivtv`, `struct ivtv_mailbox_data`, `CX2341X_MBOX_MAX_DATA`, and `u32` being visible via driver headers.

## Integration Points
Used by stream start/stop code, VBI setup, framebuffer mode programming, YUV setup, ioctl handlers, and IRQ handlers. `ivtv_api_func` integrates the ivtv mailbox backend with the generic cx2341x control handler.

## Risks
Callers must choose the right helper for context. Using a sleeping mailbox call from IRQ context can break locking; using `ivtv_api_get_data` before firmware populated a mailbox can consume stale values.

## Test/Build Signals
Compile checks validate signatures across all users. Runtime command tests should exercise both result and no-result command paths plus mailbox data reads during DMA interrupts.

# Research: sources/linux/drivers/media/common/saa7146/saa7146_vbi.c

## Purpose
`saa7146_vbi.c` implements VBI capture support for the SAA7146 video/VBI layer, including a hardware workaround, DMA3/RPS1 programming, vb2 queue operations, streaming start/stop, and IRQ completion.

## Important APIs/Data Structures
- `vbi_qops` is the exported vb2 operation table used for VBI queues.
- `saa7146_vbi_uops` provides VBI init and IRQ completion hooks to the common video/VBI layer.
- `vbi_workaround()` programs a BRS/DMA workaround for a documented SAA7146 acquisition bug.
- `saa7146_set_vbi_capture()` programs DMA3 and the RPS1 capture script for a VBI buffer.
- `vbi_pixel_to_capture` is a module-local line width of `720 * 2` bytes.
- `struct saa7146_vv`, `struct saa7146_dmaqueue`, and `struct saa7146_buf` carry VBI queue and buffer state.

## Control Flow
VBI streaming starts with `start_streaming()`, which resets sequence numbering if needed and calls `vbi_begin()`. `vbi_begin()` reserves the DMA3/BRS resource, adjusts PCI arbitration for DMA3, sets a read-timeout callback, initializes BRS depending on port selection, and may run the port-A workaround. Queued buffers are page-table initialized for DMA3, payload-sized to 16 lines across two fields, then queued to the common buffer queue. Buffer activation programs DMA3 and RPS1, enables RPS1 interrupts, and starts RPS1. IRQ completion finishes the current buffer and schedules the next.

Stop disables RPS1, its interrupt, DMA3, and timers; then queued/current buffers are returned with error state and the resource is freed.

## Dependencies
- Includes `<media/drv-intf/saa7146_vv.h>`.
- Uses coherent DMA allocation for the workaround and SAA7146 register/RPS macros.
- Uses vb2 DMA-SG plane descriptors and SAA7146 page-table helpers from the core.
- Depends on `saa7146_write_out_dma()` from `saa7146_hlp.c` and common buffer helpers from `saa7146_fops.c`.

## Integration Points
- `saa7146_vv_init()` calls `saa7146_vbi_uops.init()` when the extension advertises VBI capture.
- Core IRQ dispatch calls the VBI IRQ handler on RPS1 interrupts via `vv_callback()`.
- `saa7146_register_device()` installs `vbi_qops` for VBI video nodes.

## Risks
- The BRS workaround contains PAL-specific constants and comments warning that values are experimental.
- The workaround waits in interruptible state and must handle signals and cleanup correctly.
- VBI payload geometry is fixed to 16 lines per field and `720 * 2` bytes per line.
- Resource sharing with planar video capture also uses DMA3/BRS, so reservation ordering matters.

## Test/Build Signals
- Build coverage comes through `saa7146_vv.o`.
- Runtime signals include VBI buffer completion, timeout behavior, and successful RPS1 interrupts.
- Tests should cover port A workaround, port B path, signal interruption during workaround, start/stop streaming, queue cleanup, and concurrent resource conflict with video capture.

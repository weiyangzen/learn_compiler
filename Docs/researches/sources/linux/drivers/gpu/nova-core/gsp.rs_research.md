# Research: sources/linux/drivers/gpu/nova-core/gsp.rs

## Purpose
This file defines the GSP runtime object, log buffers, command queue ownership, and startup argument memory passed to GSP LIBOS.

## Important APIs and Data Structures
`GSP_PAGE_SHIFT` and `GSP_PAGE_SIZE` define the 4 KiB GSP page size. `PteArray` emits GSP page table entries. `LogBuffer` allocates a DMA-visible log queue and self-describes its physical pages. `Gsp` owns coherent LIBOS memory-region arguments, debugfs log buffers, a pinned `Cmdq`, and padded RM arguments.

## Control Flow
`Gsp::new()` allocates three log buffers (`loginit`, `logintr`, `logrm`), initializes the command queue, creates RM arguments from the command queue, builds a coherent LIBOS argument page describing logs and RMARGS, and exposes the logs under debugfs. `LogBuffer::new()` writes per-page DMA addresses into the buffer after the put-pointer slot.

## Dependencies
The module depends on kernel PCI/device APIs, coherent DMA, debugfs, pin-init, byte transmutation traits, command queue and GSP firmware protocol structures.

## Integration Points
`Gpu::new()` constructs `Gsp` before calling `Gsp::boot()`. `gsp/boot.rs` passes the LIBOS argument DMA address through GSP Falcon mailboxes. Debugfs exposes raw GSP log buffers for diagnostics.

## Risks
Log buffer layout is firmware-defined; incorrect PTE placement makes logs unreadable to GSP-RM. The debugfs root is accessed through a static mutable reference with documented probe-registration ordering assumptions. LIBOS memory region objects must remain alive until GSP initialization completes.

## Test/Build Signals
Signals include command queue allocation success, debugfs files `loginit`, `logintr`, and `logrm`, GSP boot consuming LIBOS arguments, and readable raw logs after firmware starts.

# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_dl.c

## Purpose
This file implements VSP1 display-list allocation, command/body pools, commit sequencing, chaining, extended display-list commands, and frame-end completion tracking.

## Important APIs/data structures
Core structures include `struct vsp1_dl_body`, `struct vsp1_dl_body_pool`, `struct vsp1_dl_cmd_pool`, `struct vsp1_dl_list`, and `struct vsp1_dl_manager`. Public APIs allocate body pools, write register/data entries, add bodies or chained lists, commit display lists, reset managers, and process frame-end IRQ state.

## Control flow
Managers preallocate display lists and bodies. Callers get a list, write registers into body0 or additional bodies, optionally attach extended commands, then call `vsp1_dl_list_commit()`. Commit fills headers, handles chains, and either enqueues directly for single-shot operation or coordinates active/queued/pending lists for continuous DRM operation. Frame-end IRQ processing advances queued lists to active, frees completed lists, and enqueues pending updates when hardware has accepted the previous header.

## Dependencies
It depends on DMA write-combined allocations against `vsp1->bus_master`, spinlocks/refcounts for pool management, and VSP1 register definitions for display-list control/status registers.

## Integration points
Every entity configuration path writes hardware registers through `vsp1_dl_body_write()`. `vsp1_drm.c` commits continuous display lists; memory-to-memory and VSPX paths use single-shot display lists through the same manager API. `vsp1_drv.c` calls `vsp1_dlm_setup()` during device initialization.

## Risks
The queued/pending logic protects against hardware races but is sensitive to correct IRQ ordering. Body sizes are fixed at 256 entries and overflow only warns then drops writes. Extended command memory layout relies on 16-byte DMA alignment.

## Test/build signals
Signals include successful DMA allocation during DLM creation, no `DLB size exceeded` warnings, proper frame-end completion flags, and stable continuous updates without stale display-list reuse.

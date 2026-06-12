# Research: sources/linux/drivers/dma/ioat/dma.c

## Purpose
`dma.c` is the IOAT runtime execution core. It handles interrupt dispatch, ring submission, descriptor reclamation, timeout recovery, and channel reset/error paths for Intel QuickData channels after they have been configured by the probe path.

## Important APIs/Data Structures
- `irqreturn_t ioat_dma_do_interrupt()` and `ioat_dma_do_interrupt_msix()` dispatch completion handling in shared-vector and per-channel MSI-X modes.
- `void ioat_issue_pending()` and `__ioat_issue_pending()` advance queued descriptors into hardware by updating `dmacount` and the DMA count register.
- `struct ioatdma_chan` is the central state holder: ring indexes (`head`, `issued`, `tail`), timers, tasklet, completion writeback, locks, and state bits.
- `struct ioat_ring_ent` wraps a hardware descriptor plus DMAengine metadata and optional SED state.
- `ioat_alloc_ring()`, `ioat_alloc_ring_ent()`, and `ioat_free_ring_ent()` create and destroy the software/hardware descriptor ring.
- `ioat_cleanup()`, `__ioat_cleanup()`, `ioat_cleanup_event()`, and `ioat_timer_event()` drive descriptor completion, callback invocation, timeout handling, and interrupt re-arming.
- `ioat_eh()` and `ioat_reset_hw()` implement error interpretation, abort/recovery, and chipset-specific reset workarounds.

## Control Flow
- Interrupt entry reads controller/channel status and schedules `cleanup_task` only for running channels.
- Submission starts with prep code having populated descriptors; `ioat_tx_submit_unlock()` assigns the cookie, publishes descriptor writes with `wmb()`, advances `head`, and optionally triggers immediate issue via `ioat_update_pending()`.
- `ioat_issue_pending()` writes the number of pending descriptors to hardware, moving the software submission frontier from `head` to `issued`.
- Completion handling reads the writeback completion address, walks descriptors from `tail` until the matching physical descriptor is seen, completes cookies, unmaps DMA mappings, invokes callbacks, frees SED state, and updates `tail`.
- The timer path covers three exceptional cases: idle/no-active maintenance, missed cleanup when completions arrived without interrupt service, and no-progress recovery when the engine appears stuck.
- Error handling first cleans completed descriptors, then inspects channel error bits, converts recoverable errors into DMAengine results, aborts remaining descriptors if needed, clears registers, and restarts the channel.
- `ioat_stop()` is the quiesce path used during teardown: it blocks further runs, flushes IRQs, deletes timers, kills the tasklet, and performs one final cleanup.

## Dependencies
- Depends on register and descriptor definitions from `dma.h`, `registers.h`, and `hw.h`.
- Uses Linux DMAengine core services such as cookie accounting, callback invocation, and descriptor unmapping from `../dmaengine.h`.
- Uses timers, tasklets, DMA coherent allocation, PCI config access, and interrupt synchronization from common kernel subsystems.

## Integration Points
- Called by prep functions in `prep.c` via `ioat_tx_submit_unlock()` and ring-space helpers.
- Hooked into the DMAengine device by `init.c` through `device_issue_pending`, `device_tx_status`, alloc/free resource callbacks, and interrupt registration.
- Exposes completion/error behavior to sysfs-tunable interrupt coalescing values written in `sysfs.c`.

## Risks
- The file uses `BUG()`/`BUG_ON()` in descriptor accounting and fatal error paths; malformed hardware state can panic the kernel instead of failing gracefully.
- Correctness depends on tight ordering between descriptor memory writes, MMIO doorbells, and cleanup index updates; regressions here can corrupt the ring or lose callbacks.
- Timeout recovery restarts and aborts active work, so subtle state mismatches can leak or double-complete transactions.
- Error handling is hardware-version-sensitive, including Broadwell MSI-X save/restore quirks and pre-3.3 PCI error clearing.

## Test/Build Signals
- Runtime self-validation is indirect: this file supports the interrupt, timeout, and cleanup behavior exercised by the IOAT self-tests triggered from `init.c`.
- There are no standalone unit tests here; confidence comes from successful DMAengine registration, interrupt-driven completions, and the self-test copy/XOR flows.
- Build-wise, this file relies on declarations from the adjacent IOAT headers and is part of the IOAT PCI driver object set rather than a standalone module.

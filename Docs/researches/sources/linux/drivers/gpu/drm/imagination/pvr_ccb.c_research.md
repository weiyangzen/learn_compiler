# Research: sources/linux/drivers/gpu/drm/imagination/pvr_ccb.c

## Purpose
This file implements PowerVR firmware command-control buffers: the kernel CCB (KCCB) used to send commands to firmware and the firmware CCB (FWCCB) used to receive firmware events. It also implements KCCB slot reservation, wait fences, command completion waits, and FWCCB command dispatch.

## Important APIs/data structures
`pvr_ccb_init()` and `pvr_ccb_fini()` allocate/map CCB storage and control objects. Public KCCB APIs include `pvr_kccb_init()`, `pvr_kccb_fini()`, `pvr_kccb_send_cmd()`, `pvr_kccb_send_cmd_powered()`, `pvr_kccb_send_cmd_reserved_powered()`, `pvr_kccb_reserve_slot()`, `pvr_kccb_release_slot()`, `pvr_kccb_wait_for_completion()`, `pvr_kccb_is_idle()`, and `pvr_kccb_wake_up_waiters()`. `struct pvr_kccb_fence` wraps `dma_fence` for asynchronous slot availability. `pvr_fwccb_process()` dispatches firmware-originated commands.

## Control flow
CCB initialization creates uncached firmware objects for the control block and ring storage, then records firmware addresses. Sending a KCCB command reserves a slot, copies the command, clears the return slot when requested, memory-barriers the write, advances the write offset, decrements reserved count, and kicks MTS. FWCCB processing drains commands by advancing read offset, dropping the FWCCB lock while handling each command, then reacquiring it. Waiters are woken on return-slot changes and when KCCB space becomes available.

## Dependencies
The file depends on firmware object allocation/mapping, PowerVR firmware interface structs, DMA fences, power management refs, free-list handling, reset/power handling, dump logging, workqueues, waitqueues, mutexes, jiffies, and DRM logging.

## Integration points
It is central to firmware communication. Queue kicks from CCCB code use reserved KCCB slots, device IRQ handling processes FWCCB and wakes KCCB waiters, and reset/free-list/dump paths consume FWCCB command data.

## Risks
Ring-buffer accounting must preserve the empty/full distinction by leaving one slot unused. Incorrect reserved-count handling can deadlock submission or overrun firmware-visible slots. Memory barriers are required before firmware is kicked. Error paths after slot reservation must release the slot.

## Test/build signals
Runtime signals include successful firmware boot, job kicks completing, KCCB waiters waking, no reserved-count WARNs at teardown, and FWCCB events being processed without unknown-command floods.

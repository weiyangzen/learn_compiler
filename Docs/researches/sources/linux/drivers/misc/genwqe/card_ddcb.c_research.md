# Research: sources/linux/drivers/misc/genwqe/card_ddcb.c

## Purpose
Implements GenWQE Device Driver Control Block queue handling. It allocates DDCB requests, builds hardware queue entries, taps or appends them to the accelerator queue, waits for completion, purges timed-out work, handles queue interrupts, and starts/stops the service-layer queue thread.

## Important APIs/Data Structures
Key public entry points are `ddcb_requ_alloc()`, `ddcb_requ_free()`, `__genwqe_enqueue_ddcb()`, `__genwqe_wait_ddcb()`, `__genwqe_purge_ddcb()`, `__genwqe_execute_raw_ddcb()`, `genwqe_setup_service_layer()`, `genwqe_finish_queue()`, and `genwqe_release_service_layer()`. It operates on `struct genwqe_dev`, `struct ddcb_queue`, `struct ddcb`, `struct ddcb_requ`, and `struct genwqe_ddcb_cmd`.

## Control Flow
Setup resets privileged cards, initializes queue MMIO offsets, allocates coherent DDCBs, starts `genwqe_card_thread`, configures MSI, and registers PF/VF IRQ handlers. Enqueue obtains the next free DDCB under `ddcb_lock`, fills command fields, copies ASIV/ATS data, computes iCRC, optionally enables completion IRQs, and either appends via the previous DDCB `NEXT` bit or writes the queue offset. The thread and IRQs wake waiters; `genwqe_check_ddcb_queue()` advances completed entries, copies ASV/status back, validates vCRC, and wakes per-DDCB and busy wait queues.

## Dependencies
Depends on GenWQE register helpers from `card_utils.c`, hardware definitions from `card_base.h`, queue layouts from `card_ddcb.h`, CRC-ITU-T, PCI/MSI, kthreads, wait queues, spinlocks, coherent DMA, and user-copy helpers for optional debug data.

## Integration Points
Used by `card_dev.c` ioctl execution and flash paths, by debugfs queue inspection, and by card setup/removal code outside this subset. PF IRQs also wake the health monitor through `health_waitq`.

## Risks
Queue correctness depends on strict DDCB ordering, endian fields, memory barriers, and atomic `cmpxchg` on the interlock word. Timeouts require purge cleanup or `ddcb_req[]` can retain stale request pointers. Fatal card states wake requests as finished, so callers must inspect return codes. `queue_wake_up_all()` wakes `ddcb_act` repeatedly rather than each index, which is suspicious but may be masked by card-state wake conditions.

## Test/Build Signals
Build requires `CONFIG_GENWQE` and kernel APIs for MSI, kthreads, and DMA. Runtime signals include `ddcbs_completed`, `ddcbs_in_flight`, `irqs_processed`, timeout logs, vCRC errors, debugfs `ddcb_info`, and successful `GENWQE_EXECUTE_DDCB` or flash ioctl completion.

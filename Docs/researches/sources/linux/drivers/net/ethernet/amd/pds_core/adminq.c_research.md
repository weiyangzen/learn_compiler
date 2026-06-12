# Research: sources/linux/drivers/net/ethernet/amd/pds_core/adminq.c

## Purpose
`adminq.c` implements completion processing and synchronous command submission for the `pds_core` AdminQ, plus handling of NotifyQ events that share the AdminQ interrupt path. It is the primary path by which higher layers and auxiliary clients submit firmware/admin commands and wait for completions.

## Important APIs/Data Structures
The exported API is `pdsc_adminq_post()`, which posts a `union pds_core_adminq_cmd`, waits for a matching `union pds_core_adminq_comp`, and maps device status to Linux errno through `pdsc_err_to_errno()`. `pdsc_process_adminq()` and `pdsc_work_thread()` process completions, while `pdsc_adminq_isr()` schedules work from the IRQ. The code operates on `struct pdsc_qcq`, `struct pdsc_queue`, `struct pdsc_cq`, `struct pdsc_q_info`, and the shared `struct pdsc` fields `adminq_lock`, `adminq_refcnt`, `adminqcq`, `notifyqcq`, `last_eid`, and `wq`.

## Control Flow
NotifyQ processing starts at `pdsc_process_notifyq()`, which walks completion entries while event IDs advance beyond `pdsc->last_eid`, emits local logging, and calls `pdsc_notify()` for link-change and reset events. AdminQ IRQ flow enters `pdsc_adminq_isr()`, refuses work if firmware is dead or the driver is stopping, queues `adminqcq.work`, and drops the temporary refcount. The work function calls `pdsc_process_adminq()`, which first drains NotifyQ, then walks AdminQ completions while completion colors match, copies completion data to the waiting request buffer, completes the per-descriptor completion, advances tails, and returns interrupt credits with rearm.

Command submission enters `pdsc_adminq_post()`. It increments the AdminQ refcount if the queue is usable, calls `__pdsc_adminq_post()` under `adminq_lock` to check ring space, verify firmware is running, copy the command into a descriptor, reinitialize completion state, advance head, and ring the doorbell. The caller then waits in short slices until completion, firmware failure, or timeout. On `-ENXIO` or `-ETIMEDOUT`, it schedules health work.

## Dependencies
This file depends on `core.h` for queue structures, state flags, doorbell helper, notifier API, and prototypes. It uses firmware-health helpers from `dev.c`/`core.c`, interrupt credit helpers from `linux/pds/pds_intr.h` through `core.h`, dynamic debug hex dumps, completions, workqueues, spinlocks, and refcounts.

## Integration Points
`core.c` allocates `adminqcq` and `notifyqcq`, initializes per-entry completions, and installs `pdsc_adminq_isr()` as the interrupt handler. `auxbus.c`, `devlink.c`, and other clients call `pdsc_adminq_post()` to issue admin commands. `core.c` also uses `adminq_refcnt` during firmware-down teardown to block new users and wait for active users to drain.

## Risks
The queue availability model is sensitive: callers must not bypass `pdsc_adminq_inc_if_up()`, and teardown depends on refcount users eventually dropping references. Ring full detection, color-based completion walking, and NotifyQ event ID ordering are all correctness points. Timeout cleanup completes an unfinished wait object to avoid waiters hanging, but stale device completions after timeout may still be a behavioral edge. Aggressive polling is controlled by `fast_poll`; misuse can increase CPU pressure.

## Test/Build Signals
Build coverage comes from compiling `pds_core.o` with this file linked. Runtime signals include successful admin command completions, NotifyQ link/reset notifications, interrupt credit rearming, absence of AdminQ timeout logs, and health work being scheduled on firmware loss. Debugfs queue counters from `debugfs.c` can corroborate accumulated AdminQ/NotifyQ work.

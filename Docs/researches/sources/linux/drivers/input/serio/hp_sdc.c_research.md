# Research: sources/linux/drivers/input/serio/hp_sdc.c

## Purpose
`hp_sdc.c` is the low-level HP System Device Controller driver. It manages the i8042-like SDC registers, interrupt demultiplexing, and a queued transaction engine used by HIL and other SDC functions.

## Important APIs/data structures
It exports hook registration APIs for timer, raw HIL, and cooked HIL interrupts: `hp_sdc_request_*_irq()` and `hp_sdc_release_*_irq()`. It also exports `__hp_sdc_enqueue_transaction()`, `hp_sdc_enqueue_transaction()`, and `hp_sdc_dequeue_transaction()`. The central static `hp_i8042_sdc hp_sdc` holds register addresses, IRQs, transaction queue `tq`, read/write cursors, hooks, interrupt mask state, and locks. `hp_sdc_transaction` sequences encode precommands, data-out, data-register writes, postcommands, read counts, callback/semaphore completion, and deallocation.

## Control flow
`hp_sdc_register()` discovers the SDC by PARISC bus or HP300 fixed addresses, initializes the controller, reads configuration registers, and enables a keepalive timer. Interrupts enter `hp_sdc_isr()`, which reads status/data, demultiplexes timer, register, raw HIL, reset/PUP, and cooked events, and feeds register replies to `hp_sdc_take()`. Writes are serialized through `hp_sdc_put()`, called from a tasklet and scheduled whenever transactions or interrupt-mask changes are pending. The tasklet also marks stalled reads dead after `HP_SDC_MAX_REG_DELAY`.

## Dependencies
The driver depends on `<linux/hp_sdc.h>`, HIL constants, semaphores, rwlocks, timers, tasklets, platform-specific byte I/O (`gsc_readb/gsc_writeb` on PARISC or HP300 I/O helpers), PARISC device discovery, and IRQ management.

## Integration points
`hp_sdc_mlc.c` registers as the raw HIL IRQ consumer and enqueues SDC transactions for HIL commands. Other SDC subfunctions can claim timer or cooked IRQ hooks. On PARISC, successful SDC init schedules delayed loading of `hp_sdc_mlc`.

## Risks
The transaction interpreter is complex and relies on multiple locks plus tasklet context. Busy-waiting on IBF is deliberately minimized but still used in rare paths. `hp_sdc_dequeue_transaction()` has a TODO about removing in-progress transactions. Timeouts call callbacks from tasklet context, which consumers must tolerate.

## Test/build signals
Build depends on supported PARISC or HP300 configurations. Runtime signals include `HP SDC at ...` log output, successful config-byte reads, no `read timeout` messages, and later HIL MLC registration.

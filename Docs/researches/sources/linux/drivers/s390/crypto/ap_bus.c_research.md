# Research: sources/linux/drivers/s390/crypto/ap_bus.c

## Purpose
`ap_bus.c` implements the s390 Adjunct Processor bus core. It registers `/sys/bus/ap`, tracks AP cards and queues, scans host AP configuration, manages adapter interrupts or polling, maintains AP masks/default-domain policy, dispatches AP drivers, and provides exported helper APIs for AP queue lookup, masks, messages, and binding completion.

## Important APIs/Data Structures
Important globals include `ap_domain_index`, `ap_max_msg_size`, `ap_queues`, `ap_perms`, `ap_attr_mutex`, QCI snapshots, scan timers/work, poll tasklet/thread, and `ap_bus_type`. Exported APIs include `ap_init_apmsg()`, `ap_release_apmsg()`, `ap_get_qdev()`, `ap_driver_register()`, `ap_driver_unregister()`, `ap_bus_force_rescan()`, `ap_owned_by_def_drv()`, `ap_apqn_in_matrix_owned_by_def_drv()`, and configuration-domain tests.

## Control Flow
Module init verifies AP instructions, initializes debug and a message mempool, parses AP masks, queries QCI, registers the bus/root device, enables adapter interrupts if possible, and schedules asynchronous scanning. Scans refresh QCI, notify drivers of config changes, select a default domain, scan adapters, create or remove card/queue devices, and rearm the scan timer. Polling and adapter interrupts schedule a tasklet that walks active queues and advances their state machines.

## Dependencies
The file depends on s390 AP instructions, QCI/APFT/QACT facilities, adapter interrupts, CHSC notifications, debugfs/debug, kthreads, timers, workqueues, mempool, and local AP card/queue helpers.

## Integration Points
`ap_card.c` and `ap_queue.c` create devices discovered here. zcrypt and pkey-related drivers register through `ap_driver_register()`. Mask sysfs attributes coordinate with driver override and default-driver reservation policy.

## Risks
The scan path is concurrency-heavy: timers, workqueue scans, forced scans, driver callbacks, and device registration share `ap_scan_bus_mutex`. Mask changes can rebind devices and must avoid conflicts with driver overrides. AP message mempool size affects no-allocation protected-key paths.

## Test/Build Signals
Signals include `/sys/bus/ap` attributes, AP card/queue device creation/removal on scans, adapter interrupt enablement, polling fallback, binding-complete uevents, mask parsing behavior, and clean module exit of timers, notifiers, root device, bus, and mempool.

# Research: sources/linux/drivers/net/ethernet/amd/pds_core/core.c

## Purpose
`core.c` contains the central runtime machinery for `pds_core`: notifier dispatch, interrupt allocation, queue/completion-queue allocation, core device initialization, setup/teardown, interrupt start/stop, and firmware health recovery.

## Important APIs/Data Structures
Exported notifier APIs are `pdsc_register_notify()`, `pdsc_unregister_notify()`, and `pdsc_notify()`. Interrupt and queue APIs include `pdsc_intr_alloc()`, `pdsc_intr_free()`, `pdsc_qcq_alloc()`, and `pdsc_qcq_free()`. Lifecycle APIs are `pdsc_setup()`, `pdsc_teardown()`, `pdsc_start()`, `pdsc_stop()`, `pdsc_fw_down()`, `pdsc_fw_up()`, `pdsc_pci_reset_thread()`, and `pdsc_health_thread()`. Important data structures are `struct pdsc_qcq`, `struct pdsc_queue`, `struct pdsc_cq`, `struct pdsc_intr_info`, and `struct pdsc_viftype`.

## Control Flow
Queue allocation creates software metadata arrays, optional MSI-X interrupt binding, coherent DMA memory for queue and completion descriptors, descriptor-to-buffer mappings, and debugfs entries. AdminQ and NotifyQ are then installed by `pdsc_core_init()`, which sends a device init command carrying queue base addresses, interrupt index, and ring sizes. The firmware returns hardware queue identifiers that become doorbell values.

`pdsc_setup()` initializes device command state and interrupts through `pdsc_dev_init()`, initializes core queues, initializes VIF type status on first setup, sets `adminq_refcnt` to one, and clears the firmware-dead state. `pdsc_teardown()` resets the device for PFs, cancels AdminQ work, frees queues and doorbell mapping, optionally frees VIF status, releases interrupts, and marks firmware dead. `pdsc_start()` unmasks the AdminQ interrupt; `pdsc_stop()` masks all allocated interrupts.

Health flow runs from `pdsc_health_thread()`. Under `config_lock`, it skips transitional driver states, checks generation-aware firmware health, calls `pdsc_fw_down()` when running firmware becomes unhealthy, or `pdsc_fw_up()` when dead firmware becomes healthy. Firmware-down prevents new AdminQ users, waits for the sole refcount, reports devlink health, notifies clients, stops interrupts, and tears down for recovery. Firmware-up rebuilds setup, restarts interrupts, updates health state, increments recovery count, and notifies clients.

## Dependencies
The file depends on `core.h`, PCI/MSI-X APIs, coherent DMA allocation, vmalloc metadata arrays, workqueues, timers indirectly through `pdsc`, debugfs helpers, device-command helpers from `dev.c`, AdminQ ISR from `adminq.c`, and PDS core register helpers.

## Integration Points
`main.c` drives `pdsc_setup()`, `pdsc_start()`, `pdsc_stop()`, reset paths, and health work scheduling. `adminq.c` relies on queue metadata and `adminq_refcnt`. `debugfs.c` observes queue and interrupt state. `auxbus.c` and external clients receive reset/link notifications through the notifier chain.

## Risks
The most important risks are teardown races between AdminQ users, interrupt work, and firmware recovery; the refcount protocol is central to avoiding use-after-free. Queue memory alignment is manually enforced using page alignment over coherent allocations. NotifyQ uses contiguous queue/CQ allocation, which differs from normal QCQ allocation and must remain consistent with firmware expectations. Health recovery can trigger PCI reset work when PCI reads return bad status, so deadlock avoidance around `config_lock` and reset callbacks is critical.

## Test/Build Signals
Compile-time signals include successful linkage of queue, interrupt, AdminQ, debugfs, and devcmd symbols. Runtime signals include successful AdminQ/NotifyQ init, visible debugfs queue entries, interrupts unmasking and rearming, devlink health reporter recovery transitions, and clean recovery after simulated firmware down/up or PCI reset.

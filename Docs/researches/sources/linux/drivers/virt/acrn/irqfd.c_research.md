# Research: sources/linux/drivers/virt/acrn/irqfd.c

## Purpose
Provides ACRN irqfd support, allowing userspace eventfd notifications to inject MSI interrupts into a user VM. It mirrors the common virtual-device pattern where eventfd readiness becomes an interrupt injection into a guest.

## Important APIs/Data Structures
The central structure is `struct hsm_irqfd`, which stores the VM, eventfd context, poll table, waitqueue entry, async shutdown work, list entry, and MSI address/data. Public entry points are `acrn_irqfd_config()`, `acrn_irqfd_init()`, and `acrn_irqfd_deinit()`. Internal operations include `acrn_irqfd_assign()`, `acrn_irqfd_deassign()`, `hsm_irqfd_wakeup()`, and `hsm_irqfd_shutdown()`.

## Control Flow
Assign opens the passed fd, converts it to an `eventfd_ctx`, installs a custom poll wait entry, checks for duplicate eventfd use in `vm->irqfds`, adds it to the VM list, and polls once for pending events. When the eventfd signals `POLLIN`, `hsm_irqfd_wakeup()` calls `acrn_msi_inject()`. When it sees `POLLHUP`, it queues shutdown work on the VM irqfd workqueue so cleanup runs outside the waitqueue lock.

## Dependencies
Uses Linux eventfd, file descriptor lookup, poll waitqueues, workqueues, mutexes, and ACRN VM MSI injection from `vm.c`. It depends on `struct acrn_irqfd`, `struct acrn_msi_entry`, and VM irqfd fields declared in ACRN headers.

## Integration Points
VM setup calls `acrn_irqfd_init()` after VM creation, and VM destruction calls `acrn_irqfd_deinit()`. Userspace configures assignment or deassignment through `acrn_irqfd_config()` with `ACRN_IRQFD_FLAG_DEASSIGN`. MSI delivery goes through `acrn_msi_inject()`, which issues the hypercall.

## Risks
Correct cleanup depends on holding `vm->irqfds_lock` while removing waitqueue entries and list nodes. Duplicate detection only rejects the same eventfd context within a VM. The `acrn_irqfd_deinit()` order destroys the workqueue before taking the lock and shutting down entries, so any already queued shutdown work must not be required for correctness after destroy.

## Test/Build Signals
Build validation comes through ACRN driver compilation. Runtime signals include successful assignment/deassignment, eventfd-triggered MSI delivery, duplicate eventfd rejection, POLLHUP cleanup, and VM teardown with active irqfds.

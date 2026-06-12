# Research: sources/linux/drivers/misc/pvpanic/pvpanic.c

## Purpose
Implements the common pvpanic event core used by PCI and MMIO transports. It reports guest panic, crash-loaded, and shutdown events to a hypervisor register and exposes capability/event selection through sysfs.

## Important APIs/Data Structures
`struct pvpanic_instance` stores the register base, capability mask, enabled event mask, optional `sys_off_handler`, and list node. Exported APIs are `devm_pvpanic_probe()` and `pvpanic_dev_groups`. Global state is `pvpanic_list` protected by `pvpanic_lock`.

## Control Flow
Module init initializes the list/lock and registers a high-priority panic notifier. Transport probe reads capability from the device register, initializes enabled events, optionally registers a shutdown sys-off handler, adds the instance to the global list, and registers managed removal. Panic notification chooses `PVPANIC_CRASH_LOADED` when crash kexec is loaded, otherwise `PVPANIC_PANICKED`, then writes supported/enabled events to all instances. Sysfs `events` updates the enabled mask and synchronizes shutdown handler registration.

## Dependencies
Depends on panic notifier, kexec state, sys-off handlers, sysfs, I/O accessors, spinlocks, lists, and pvpanic UAPI event bits.

## Integration Points
Called by `pvpanic-mmio.c` and `pvpanic-pci.c`. Hypervisor-visible event writes are one byte to each device base. Sysfs groups are attached by transport drivers.

## Risks
`pvpanic_send_event()` uses `spin_trylock()` and silently drops events if the lock is busy, which is intentional for panic context but can lose notifications. Event mask updates are not protected by the same spinlock, so sysfs changes race benignly with event delivery.

## Test/Build Signals
Runtime tests should verify capability masking, invalid event rejection, panic notifier registration/unregistration, shutdown sys-off registration toggling, and event writes for all active instances.

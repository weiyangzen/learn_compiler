# Research: sources/linux/drivers/iio/trigger/iio-trig-sysfs.c

## Purpose
This driver provides user-created IIO triggers controlled through sysfs. Users add/remove numbered triggers and manually fire them by writing to a per-trigger `trigger_now` attribute.

## Important APIs/Data Structures
- `struct iio_sysfs_trig` stores an IIO trigger, `irq_work`, numeric ID, and list node.
- Global `iio_sysfs_trig_list` with mutex tracks active triggers.
- Root attributes `add_trigger` and `remove_trigger` manage trigger instances.
- Per-trigger `trigger_now` queues hard IRQ work that calls `iio_trigger_poll()`.
- A synthetic device `iio_sysfs_trig_dev` hosts the management attributes on the IIO bus.

## Control Flow
Module init initializes and adds the management device. Writing an ID to `add_trigger` checks for duplicates, allocates a trigger named `sysfstrig%d`, initializes IRQ work, registers the trigger, adds it to the list, and increments the module refcount. Writing an ID to `remove_trigger` unregisters the trigger, syncs pending IRQ work, frees state, removes it from the list, and drops the module refcount. Writing `trigger_now` queues work to poll consumers.

## Dependencies
The driver depends on IIO bus/trigger core, sysfs device attributes, linked lists, mutexes, IRQ work, and module refcounting. It is selected by `CONFIG_IIO_SYSFS_TRIGGER`, which selects `IRQ_WORK`.

## Integration Points
This is a manual test/control trigger for IIO devices. It integrates with sysfs management under the IIO bus and uses IRQ work to provide poll behavior closer to interrupt context than direct sysfs execution.

## Risks
Duplicate IDs and missing IDs return `-EINVAL`, so user tooling must handle manual lifecycle. The module keeps itself referenced while triggers exist; leaks in add/remove paths would block unload. Manual trigger timing is user-space dependent and unsuitable for precise sampling.

## Test/Build Signals
Build with sysfs and IRQ work. Runtime tests should add a trigger, bind it to a buffered IIO device, write `trigger_now`, observe one sample, remove the trigger, and unload the module with no active list entries.

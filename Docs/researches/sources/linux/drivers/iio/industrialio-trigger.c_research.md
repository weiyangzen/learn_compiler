# Research: sources/linux/drivers/iio/industrialio-trigger.c

## Purpose
- Implements the IIO trigger core: trigger allocation, registration, lookup, polling, sub-IRQ fanout to consumers, poll-function allocation, trigger selection sysfs, and trigger suspend/resume helpers.
- Lets IIO devices use external or own-device triggers for buffered capture and triggered events.

## Important APIs/data structures
- `iio_trigger_ida` assigns trigger IDs; `iio_trigger_list` and `iio_trigger_list_lock` maintain the global registered trigger list.
- `struct iio_trigger` contains a device, name, sub-IRQ base, IRQ chip, consumer bitmap pool, use count, reenable work, ops, owner, and attached-own-device state.
- Exported APIs include `iio_trigger_register()`, `iio_trigger_unregister()`, `iio_trigger_set_immutable()`, `iio_trigger_poll()`, `iio_trigger_generic_data_rdy_poll()`, `iio_trigger_poll_nested()`, `iio_trigger_notify_done()`, `iio_pollfunc_store_time()`, `iio_alloc_pollfunc()`, `iio_dealloc_pollfunc()`, `__iio_trigger_alloc()`, `iio_trigger_free()`, `__devm_iio_trigger_alloc()`, `devm_iio_trigger_register()`, own-trigger validators, trigger consumer register/unregister, and suspend/resume helpers.
- `current_trigger` sysfs in the `trigger` group lets userspace bind a trigger by name unless the trigger is immutable.

## Control flow
- Trigger allocation creates a trigger object, allocates a range of sub-IRQ descriptors sized by `CONFIG_IIO_CONSUMERS_PER_TRIGGER`, formats the trigger name, initializes an IRQ chip and simple handlers for each sub-IRQ, sets parent/type/bus, and initializes the device.
- Registration assigns a trigger ID, names the trigger device `triggerN`, adds it as a device, rejects duplicate trigger names under the global list lock, and inserts it into the global trigger list.
- Consumers write `current_trigger`; the store path refuses changes during triggered buffer mode or when readonly, acquires the named trigger, validates it through device and trigger callbacks, swaps references, and attaches/detaches event pollfuncs if the device supports triggered events.
- Buffered triggered mode attaches `indio_dev->pollfunc` through `iio_trigger_attach_poll_func()`, which pins the IIO driver module, allocates a trigger sub-IRQ, requests a threaded IRQ, enables the trigger if this is the first user, and records own-device attachment state.
- Trigger producers call `iio_trigger_poll()` from hard IRQ context or `iio_trigger_poll_nested()` from thread context. The trigger sets its use count and dispatches enabled sub-IRQs; disabled slots immediately notify done.
- Consumers call `iio_trigger_notify_done()` after handling. When the last consumer completes, the trigger `reenable` op runs directly or via workqueue for atomic hard-IRQ paths.
- Detach disables the trigger if this was the last user, frees the IRQ, releases the sub-IRQ pool slot, drops the module reference, and clears the pollfunc IRQ.

## Dependencies
- Depends on Linux device, IRQ descriptor/chip/handler APIs, interrupt request/free APIs, IDA, list/mutex/bitmap, workqueues, module references, and allocation.
- Depends on IIO trigger, trigger consumer, opaque core, and bus declarations.
- Requires driver-supplied trigger ops such as `set_trigger_state`, `reenable`, and `validate_device`, plus IIO device `validate_trigger` callbacks where needed.

## Integration points
- `industrialio-core.c` registers the trigger consumer sysfs group when device modes include triggered modes and calls unregister during device release.
- `industrialio-buffer.c` attaches and detaches poll functions when enabling or disabling triggered buffers.
- `industrialio-triggered-event.c` allocates `pollfunc_event`, and this file attaches it when `current_trigger` changes.
- Software triggers created through `industrialio-sw-trigger.c` eventually register here as normal trigger devices.

## Risks
- The fixed `CONFIG_IIO_CONSUMERS_PER_TRIGGER` sub-IRQ pool can be exhausted; attach logs an error and fails.
- Reenable is race-sensitive around last interrupt delivery and trigger removal; atomic paths defer reenable to workqueue and depend on driver state checks.
- `current_trigger_store()` checks current mode under `mlock` but then performs lookup and validation outside that scoped lock; callers rely on surrounding IIO state discipline.
- Trigger unregister has an in-source comment noting a possible issue around `device_del()`, so lifetime ordering deserves attention.
- Own-trigger detection uses shared parent device identity; complex device hierarchies may need explicit validation callbacks.
- Module pinning protects the IIO device driver while pollfuncs are attached; mismatched attach/detach paths can leak module references or IRQs.

## Test/build signals
- Build signals include IRQ descriptor allocation, trigger device groups, exported trigger APIs, and integration with IIO bus symbols.
- Runtime tests should cover trigger allocation/free, duplicate name rejection, registration/unregistration, `current_trigger` binding/unbinding, immutable triggers, validation callback failures, sub-IRQ exhaustion, attach/detach around buffer enable/disable, and event pollfunc attach.
- Interrupt tests should cover hard-IRQ `iio_trigger_poll()`, nested threaded polling, `iio_trigger_notify_done()`, reenable callback behavior, and suspend/resume disabling of pollfunc IRQs.

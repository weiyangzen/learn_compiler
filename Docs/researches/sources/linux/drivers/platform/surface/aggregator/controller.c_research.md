# Research: sources/linux/drivers/platform/surface/aggregator/controller.c

## Purpose
`controller.c` implements the main Surface Aggregator controller logic above the SSH request transport layer. It manages sequence/request IDs, controller lifecycle and state transitions, event notifier registration, event completion queues, synchronous request submission, EC notification commands, ACPI/OF capability loading, and wake IRQ handling.

## Important APIs and Data Structures
- Safe counters `ssh_seq_counter` and `ssh_rqid_counter` generate SSH sequence and request IDs with `cmpxchg`.
- `struct ssam_nf`, `struct ssam_nf_head`, and `struct ssam_nf_refcount_entry` implement SRCU notifier chains and RB-tree reference counting for enabled events.
- `struct ssam_event_item`, `struct ssam_event_queue`, and `struct ssam_cplt` queue EC events onto a dedicated workqueue before invoking notifiers.
- Controller lifecycle APIs include `ssam_controller_init()`, `ssam_controller_start()`, `ssam_controller_shutdown()`, `ssam_controller_destroy()`, `ssam_controller_suspend()`, and `ssam_controller_resume()`.
- Request APIs include `ssam_request_write_data()`, sync request allocation/init/free/submit, `ssam_request_do_sync()`, and `ssam_request_do_sync_with_buffer()`.
- Notification APIs include `ssam_notifier_register()`, `__ssam_notifier_unregister()`, `ssam_controller_event_enable()`, `ssam_controller_event_disable()`, and restore/disable helpers for suspend/hibernate.
- IRQ APIs include `ssam_irq_setup()`, `ssam_irq_free()`, `ssam_irq_arm_for_wakeup()`, and `ssam_irq_disarm_wakeup()`.

## Control Flow
Initialization sets counters, loads controller capabilities, initializes the SSH request transport layer, initializes the completion system, and enters the initialized state. Starting moves the controller to `SSAM_CONTROLLER_STARTED` and allows client requests. Incoming SSH events are handled by `ssam_handle_event()`, converted into `ssam_event_item`s, queued by target/event ID, and processed in bounded batches on the completion workqueue. Notifier registration increments event enable refcounts and sends EC enable commands only for the first user; unregistration decrements and disables when the last user leaves.

Synchronous requests allocate or initialize `struct ssam_request_sync`, write SSH command data with a generated sequence and request ID, submit it through the request transport layer, and complete via `ssam_request_sync_complete()`. Power-management entry points transition the controller between started and suspended states, while core driver code sends D0/display notifications around those transitions.

## Dependencies
- Linux synchronization primitives: kref, rwsem, mutex, SRCU, spinlock, workqueue, RB-tree, completions, and atomics.
- ACPI/OF/device APIs for capability loading and IRQ/GPIO setup.
- SSAM public controller and serial hub headers.
- Local transport layers `ssh_request_layer.h` and message builder `ssh_msgb.h`.
- Tracepoints via local `trace.h`.

## Integration Points
- `core.c` owns the serdev driver and calls lifecycle, PM, notification, and IRQ helpers from this file.
- `bus.c` uses controller state locks and references when adding client devices.
- Client drivers use exported request and notifier APIs to communicate with the EC.
- `ssh_rtl_ops.handle_event` bridges the lower SSH request layer to the SSAM event completion system.

## Risks
- State locking must be respected: request users rely on `SSAM_CONTROLLER_STARTED` and read-side state locks, while lifecycle transitions require the write lock.
- Event enable refcounting is split between notifier registration and EC commands; partial failures need rollback to avoid stale EC event state.
- Completion flushing intentionally does not guarantee every rescheduled event is processed, so shutdown paths must tolerate residual events.
- Capability loading varies by ACPI `_DSM` availability and OF properties; incorrect defaults can affect power or buffer behavior.
- Wake IRQ handling and PM notifications are hardware-sensitive and have multiple recovery paths that log but continue on some failures.

## Test and Build Signals
- Building `surface_aggregator.o` validates dependencies on transport layers, tracepoints, ACPI/OF, and exported symbols.
- Runtime signals include firmware version requests, successful D0/display notifications, client request completion, event notifier callbacks, and wake IRQ setup.
- Error-injection config can exercise request/transport failure paths when enabled.

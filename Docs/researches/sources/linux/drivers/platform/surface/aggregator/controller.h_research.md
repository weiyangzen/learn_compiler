# Research: sources/linux/drivers/platform/surface/aggregator/controller.h

## Purpose
`controller.h` defines the internal Surface Aggregator controller structures and helper declarations shared between the core, bus, and controller implementation. It is the private structural contract for SSAM controller state, completion queues, notifier storage, counters, capabilities, and inline transport glue.

## Important APIs and Data Structures
- `struct ssh_seq_counter` and `struct ssh_rqid_counter` store sequence/request ID counter values.
- `struct ssam_nf_head` and `struct ssam_nf` hold SRCU notifier heads and event activation refcounts.
- `struct ssam_event_item`, `struct ssam_event_queue`, `struct ssam_event_target`, and `struct ssam_cplt` define queued event delivery infrastructure.
- `enum ssam_controller_state` distinguishes uninitialized, initialized, started, stopped, and suspended states.
- `struct ssam_controller_caps` stores ACPI/OF-provided SSH power, buffer, idle timeout, and D3 close-handle capabilities.
- `struct ssam_controller` combines lifetime reference count, state lock, SSH request transport layer, completion system, counters, IRQ state, and capabilities.
- Inline helpers bridge receive and write-wakeup calls into the lower packet transport layer.

## Control Flow
This header mainly declares control-flow entry points. In use, `core.c` allocates a controller, calls `ssam_controller_init()`, opens/configures the serdev transport, starts the controller, and later uses suspend/resume/shutdown/destroy helpers. Lower-level serial callbacks call `ssam_controller_receive_buf()` and `ssam_controller_write_wakeup()` to feed the SSH packet layer.

## Dependencies
- Linux headers for kref, list, mutex, rbtree, rwsem, serdev, spinlock, SRCU, workqueue, and types.
- Public SSAM controller and serial hub headers.
- Local `ssh_request_layer.h` for `struct ssh_rtl` and packet/request-layer helpers.

## Integration Points
- Included by `controller.c`, `core.c`, and `bus.c`.
- Provides logging macros that forward to request transport layer logging.
- Exposes lifecycle, notifier, IRQ, firmware-version, and PM notification helpers to the core driver.
- The bus uses controller state and locking semantics indirectly through public functions declared elsewhere and structure state visible here.

## Risks
- The controller struct exposes internal state to multiple local files, so state transitions and locking conventions must remain consistent.
- Inline receive/write-wakeup helpers assume `ctrl->rtl.ptl` is initialized and not already shut down.
- Capability fields are hardware contract data; wrong interpretation can affect UART behavior and suspend/resume.

## Test and Build Signals
- Successful build of `core.o`, `controller.o`, and optional `bus.o` validates this private interface.
- Runtime receive/write paths validate that serdev callbacks can feed the packet layer and wake TX.
- Lockdep can help detect misuse of the controller read/write state lock.

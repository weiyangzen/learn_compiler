# Research: sources/linux/drivers/scsi/isci/remote_device.h

## Purpose

`remote_device.h` defines the ISCI remote-device object and public interface. It provides lifecycle flags, state enums, RNC linkage, reference helpers, request-count helpers, and prototypes for discovery, teardown, I/O, task management, abort, suspend/resume, and reset flows.

## Important APIs/Data Structures

- `enum sci_remote_device_not_ready_reason_code` records why a device is not accepting normal I/O, including start, stop, SATA request, SATA SDB error FIS, and SMP request cases.
- `struct isci_remote_device` stores flags, kref, associated ISCI port and libsas `domain_device`, port list node, state machine, port width, connection rate, owning port, remote node context, started request count, SATA/SMP `working_request`, not-ready reason, and abort-resume callback state.
- Flag bits include start/stop pending, allocated, gone, I/O ready, NCQ error, link-hang enabled, abort path active, and abort-path resume pending.
- `REMOTE_DEV_STATES` defines the common, STP, and SMP state machine states used by `remote_device.c`.
- Inline helpers include `isci_get_device`, `isci_lookup_device`, `isci_put_device`, `rnc_to_dev`, and `sci_remote_device_decrement_request_count`.
- Public prototypes cover libsas found/gone callbacks, stop, request termination, frame/event handling, I/O/task start, I/O completion, hardware post, abort safety, suspend/resume/reset, and hang-detection control.

## Control Flow

- The header establishes that device references must be manipulated under `sci_lock` for lookup/get operations.
- A libsas discovery path is expected to call `isci_remote_device_found`, then I/O paths use `sci_remote_device_start_io`/`complete_io` or `start_task`, and removal uses `isci_remote_device_gone`.
- The state enum describes the legal progression implemented in `remote_device.c`: initial to stopped, stopped to starting, starting to ready, ready to protocol-specific substates, then stopping/stopped/final or resetting/failed as needed.
- The inline lookup refuses devices marked `IDEV_GONE`, preventing new users from attaching after removal begins.

## Dependencies

- Includes `<scsi/libsas.h>` and `<linux/kref.h>` for libsas device types and reference counting.
- Includes `scu_remote_node_context.h`, `remote_node_context.h`, and `port.h`, tying every remote device to an RNC and an ISCI port.
- Depends on request types through forward declarations/prototypes and on `enum sci_status` from included driver headers.

## Integration Points

- `remote_device.c` implements the declared state machine and lifecycle.
- `port.c` inspects `IDEV_GONE` when link-down removes the last phy on a port, and remote devices call back into port APIs for I/O accounting.
- `port.h` includes a `remote_dev_list`; instances of `struct isci_remote_device` are linked there through the `node` field.
- Request and task management code outside this listed subset call the prototypes here to start, complete, abort, terminate, and reset target devices.

## Risks

- The object combines libsas lifetime, hardware RNC lifetime, and request lifetime. Incorrect reference or flag handling can create use-after-free or leaked device slots.
- `isci_lookup_device` depends on `dev->lldd_dev` and `IDEV_GONE`; callers must hold the expected lock to avoid racing removal.
- State enum order must match `remote_device.c`'s state table. Any inserted or reordered state needs a corresponding table update.
- `working_request` is a single pointer used for non-NCQ STP and SMP command states, so callers must respect serialization.
- Request-count decrement warns on underflow but cannot restore lost accounting.

## Test/Build Signals

- Header-level build signals include all users agreeing on flag bits, enum values, struct layout, and function prototypes.
- Runtime signals are produced by `remote_device.c`: wrong-state warnings, start/stop wait completion, abort/resume waits, and request-count warnings.
- Validation should cover lookup during removal, kref get/put balance, request-count balance, STP/SMP state transitions, and RNC-to-device conversion.
- No standalone tests are defined here.

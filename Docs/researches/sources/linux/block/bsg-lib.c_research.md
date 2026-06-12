# Research: sources/linux/block/bsg-lib.c

## Purpose
`bsg-lib.c` is the helper library that builds block-SCSI-generic (BSG) request queues on top of blk-mq and provides common job lifecycle handling. It bridges user-facing SG v4 passthrough requests and low-level driver job callbacks.

## Important APIs/data structures
- `struct bsg_set`: private wrapper containing a `blk_mq_tag_set`, the registered `bsg_device`, and driver-provided `job_fn` / `timeout_fn`.
- SG passthrough helper:
  - `bsg_transport_sg_io_fn()`: generic SG_IO_v4-to-request translation for SCSI transport requests.
- Job lifecycle helpers:
  - `bsg_job_put()`
  - `bsg_job_get()`
  - `bsg_job_done()`
- Queue setup/teardown API:
  - `bsg_setup_queue()`
  - `bsg_remove_queue()`
- blk-mq request ops:
  - `bsg_queue_rq()`
  - `bsg_init_rq()`
  - `bsg_exit_rq()`
  - `bsg_complete()`
  - `bsg_timeout()`
- Internal mapping helpers:
  - `bsg_prepare_job()`
  - `bsg_map_buffer()`
  - `bsg_teardown_job()`

## Control flow
- `bsg_setup_queue()` creates the end-to-end BSG queue:
  - allocates `bsg_set`,
  - initializes a single-hardware-queue blk-mq tag set with blocking semantics and per-request `struct bsg_job` private data,
  - allocates the request queue,
  - sets the default SG timeout,
  - registers a character-device-facing `bsg_device` via `bsg_register_queue()`.
- User SG passthrough path:
  - `bsg_transport_sg_io_fn()` validates protocol/subprotocol and `CAP_SYS_RAWIO`,
  - allocates one or two driver requests (for bidi transfers),
  - copies the user request payload,
  - maps user data buffers into bios,
  - executes the request synchronously with `blk_execute_rq()`,
  - translates completion/result fields back into `sg_io_v4`,
  - copies reply payload to userspace and tears everything down.
- blk-mq dispatch path for driver-provided job handling:
  - `bsg_queue_rq()` starts the request, grabs a device reference from `q->queuedata`, prepares a `bsg_job`, and calls the low-level `job_fn`.
  - If the callback accepts the job (`ret == 0`), completion becomes asynchronous and the driver must later call `bsg_job_done()`.
  - `bsg_job_done()` stores result metadata and completes the blk-mq request unless timeout fault injection wants to fake a timeout.
- Completion/teardown:
  - blk-mq `complete` op is `bsg_complete()`, which drops the job kref.
  - Final destruction happens in `bsg_teardown_job()`: release the device reference, free SG lists, and end the request.
- Queue teardown uses `bsg_remove_queue()` to unregister the char device, destroy the queue, free the tag set, and free `bsg_set`.

## Dependencies
- BSG UAPI and kernel interfaces (`linux/bsg.h`, `linux/bsg-lib.h`).
- blk-mq queue/tag-set/request machinery.
- SG/Scsi support (`scsi_cmnd.h`, `sg.h`).
- User-buffer mapping helpers such as `blk_rq_map_user()`.
- Timeout fault injection via `blk_should_fake_timeout()`.

## Integration points
- Driver subsystems use `bsg_setup_queue()` to get a complete BSG queue and char-device endpoint with a custom `job_fn` and optional timeout handler.
- Depends on `bsg.c` for queue registration/unregistration and the user-visible `/dev/bsg/*` device node.
- Uses `q->queuedata` as the device handle expected by low-level job code.
- Integrates with blk-mq completion, timeout, and request-private-data lifecycles.

## Risks
- User-pointer handling is complex: request payloads, bidi payloads, and reply buffers all need correct allocation, copy, map, unmap, and free ordering.
- `bsg_job_done()` may suppress immediate completion under timeout fault injection; drivers/tests that assume completion always follows directly can be surprised.
- Device references are split between queue dispatch and job lifetime. Any mismatch between `get_device()`/`put_device()` and kref transitions would leak or prematurely free device state.
- Queue teardown assumes no active users remain after unregister/destroy; long-lived driver bugs here would surface as in-flight request lifetime problems.

## Test/build signals
- Exported symbols:
  - `bsg_job_put`
  - `bsg_job_get`
  - `bsg_job_done`
  - `bsg_remove_queue`
  - `bsg_setup_queue`
- Uses default SG timeout setup and optional timeout callback, so timeout behavior is easy to exercise.
- Explicit error unwinding in `bsg_transport_sg_io_fn()` and `bsg_setup_queue()` provides many failure-path signals worth testing.

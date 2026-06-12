# Research: sources/linux/drivers/hid/uhid.c

## Purpose
`uhid.c` implements the `/dev/uhid` misc device, allowing userspace to create and drive virtual HID devices through the kernel HID subsystem. It bridges userspace events with a `hid_ll_driver`.

## Important APIs/Data Structures
`struct uhid_device` stores per-open state: device lock, running flag, report descriptor data, `struct hid_device`, input buffer, output event ring, blocking report request state, wait queues, spinlock, report mutex, and worker. `uhid_hid_driver` implements low-level HID callbacks for start/stop/open/close/parse/raw_request/output_report. File operations implement open, release, read, write, and poll. Userspace events are `struct uhid_event` values from `linux/uhid.h`.

## Control Flow
Opening `/dev/uhid` allocates a fresh `uhid_device`. A userspace `UHID_CREATE` or `UHID_CREATE2` write copies the report descriptor, allocates a HID device, marks it running, and schedules a worker to call `hid_add_device()` outside `devlock` so HID probe-time feature requests can round-trip to userspace. HID callbacks queue `UHID_START`, `STOP`, `OPEN`, `CLOSE`, `OUTPUT`, `GET_REPORT`, and `SET_REPORT` events to the userspace-readable ring. Userspace writes input reports into the HID core through `UHID_INPUT`/`INPUT2` and completes blocking report requests with reply events. Release destroys any HID device, cancels work, frees queued events, and releases state.

## Dependencies
The file depends on miscdevice, file operations, HID core, input, wait queues, mutexes, spinlocks, compat syscall handling, credentials, and usercopy helpers.

## Integration Points
It registers misc minor `UHID_MINOR` with name `uhid`. Virtual devices enter the normal HID stack through `hid_add_device()` and `hid_parse_report()`, enabling normal HID drivers to bind to userspace-backed devices. Poll/read/write are the userspace ABI.

## Risks
Concurrency is subtle: `running` can be cleared by the worker without `devlock`, report waits use both `report_lock` and `qlock`, and queued events can be dropped when the fixed ring is full. `UHID_CREATE` contains a userspace pointer and is rejected when file credentials differ from current credentials. Blocking report requests time out after 5 seconds and fail if the device stops. `uhid_char_release()` calls destroy even if no HID was created; `uhid_dev_destroy()` returns `-EINVAL` but release ignores that.

## Test/Build Signals
Build requires `CONFIG_UHID` context and HID/input/misc APIs. Runtime tests should create/destroy virtual HID devices, parse descriptors, deliver input reports, read lifecycle events, exercise blocking GET/SET_REPORT replies and timeouts, test nonblocking reads/poll, validate compat `UHID_CREATE`, and verify queue-full behavior.

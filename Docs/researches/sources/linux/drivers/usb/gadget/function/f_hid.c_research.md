# Research: sources/linux/drivers/usb/gadget/function/f_hid.c

## Purpose

`f_hid.c` implements the USB HID gadget function. It presents a HID interface to the USB host while exposing a `/dev/hidgN` character device to userspace. Userspace writes input reports to the host, reads output reports from the host, supplies a HID report descriptor through configfs options, and can respond to host `GET_REPORT` class requests through ioctl-managed report storage.

The function supports two host-to-device report paths. With an interrupt OUT endpoint, host output reports are completed on the OUT endpoint and queued for userspace reads. Without an OUT endpoint, host `SET_REPORT` control requests on ep0 are copied into a setup-report buffer and delivered through reads. The `no_out_endpoint` configfs option selects the control-request path.

## Important APIs and Data Structures

- `struct f_hidg` is the main per-function object. It stores HID configuration, report descriptor and report length, endpoint interval configuration, OUT endpoint mode, read/write wait queues and spinlocks, endpoint pointers, a reusable IN request, GET_REPORT state, report cache list, workqueue, character device, and embedded `struct usb_function`.
- `struct f_hidg_req_list` wraps completed interrupt OUT requests with a current read offset so userspace can consume a report across multiple reads before the request is requeued.
- `struct report_entry` stores one `struct usb_hidg_report` in the report list used to service `GET_REPORT` requests by report ID.
- Static descriptors include one HID interface descriptor, one HID descriptor, interrupt IN and optional interrupt OUT descriptors for full, high, and super speed, and super-speed companion descriptors.
- Character-device operations are collected in `f_hidg_fops`: open, release, read, write, poll, ioctl, compat ioctl, and no-op llseek.
- Configfs attributes are built from `hid_attrs`: `subclass`, `protocol`, `no_out_endpoint`, `report_length`, `interval`, `report_desc`, and read-only `dev`.
- Public setup/cleanup helpers `ghid_setup()` and `ghid_cleanup()` register/unregister the `hidg` class and character-device major/minor range.

## Control Flow

Function instances are created through `hidg_alloc_inst()`. The first instance initializes the `hidg` device class and character-device region through `ghid_setup()`, then allocates a minor with `hidg_get_minor()`. Configfs attributes populate `struct f_hid_opts`, but stores reject changes after the option object is referenced by a live function.

`hidg_alloc()` copies options into a new `struct f_hidg`, initializes spinlocks, wait queues, report lists, the embedded device object, report descriptor copy, and USB function callbacks. It uses `!opts->no_out_endpoint` to determine whether an interrupt OUT endpoint should be configured.

`hidg_bind()` allocates an ep0 request for GET_REPORT responses, attaches strings, gets an interface number, autoconfigures the interrupt IN endpoint and optional interrupt OUT endpoint, fills descriptor fields from the options, synchronizes endpoint addresses across speeds, assigns either one-endpoint or two-endpoint descriptor arrays, creates a GET_REPORT workqueue, allocates a cdev, and publishes the character device with `cdev_device_add()`.

`hidg_set_alt()` enables or restarts endpoints for the selected alternate setting. It configures and enables the IN endpoint, allocates the reusable IN request used by userspace writes, and, when `use_out_ep` is true, configures and enables the OUT endpoint and queues `hidg->qlen` OUT requests. It then clears `disabled`, installs `hidg->req`, clears `write_pending`, and wakes writers.

Userspace write flow enters `f_hidg_write()`. It waits until no previous write is pending, copies at most `report_length` bytes into the reusable IN request, configures request fields, verifies the IN endpoint is enabled, queues the request, and returns the report byte count. `f_hidg_req_complete()` marks the write not pending and wakes the write queue.

Userspace read flow is mode-dependent. In interrupt OUT mode, `hidg_intout_complete()` places completed OUT requests on `completed_out_req`, and `f_hidg_intout_read()` removes the first entry, copies available bytes to userspace, then either requeues the fully consumed request or puts the partially consumed entry back on the list. In setup SET_REPORT mode, `hidg_setup()` assigns `hidg_ssreport_complete()` as the ep0 completion for `HID_REQ_SET_REPORT`; that completion copies the report into `set_report_buf`, and `f_hidg_ssreport_read()` hands it to userspace.

Class control requests are handled in `hidg_setup()`. It supports `GET_REPORT`, `GET_PROTOCOL`, `GET_IDLE`, `SET_REPORT`, `SET_PROTOCOL`, `SET_IDLE`, and standard HID/report descriptor reads. `GET_REPORT` records requested report ID and length under `get_report_spinlock`, queues work, and returns without immediately queuing ep0. `get_report_workqueue_handler()` either sends a cached non-userspace report immediately or wakes userspace through `get_id_queue`, waits up to `GET_REPORT_TIMEOUT_MS`, and then sends the updated cached report or a zero-filled report.

Userspace participates in GET_REPORT through ioctls. `GADGET_HID_READ_GET_REPORT_ID` returns the current requested report ID. `GADGET_HID_WRITE_GET_REPORT` copies a `usb_hidg_report` from userspace, updates or appends the cached report by ID, and wakes the GET_REPORT wait queue if it satisfies the pending request.

Disable and teardown paths stop endpoints and wake blocked I/O. `hidg_disable()` disables IN and OUT endpoints, frees completed OUT requests, cancels pending GET_REPORT state, marks reads disabled, frees the write request when possible, and nulls `hidg->req`. `hidg_unbind()` removes the cdev, destroys the workqueue, and frees descriptors. `hidg_free()` drops the device reference and function option refcount; final instance teardown releases the minor and cleans up the class when no minors remain.

## Dependencies

The driver depends on USB gadget composite APIs for function registration, endpoint autoconfiguration, descriptor assignment, endpoint enable/disable, control request handling, and request queuing. It uses HID protocol constants and descriptor structures from kernel HID headers and exposes userspace ioctls/types from `uapi/linux/usb/g_hid.h`.

Character-device integration uses `class_register`, `alloc_chrdev_region`, `cdev_alloc`, `cdev_device_add`, `cdev_device_del`, `device_initialize`, and per-minor `dev_t` management through an IDA. Configfs integration uses function-instance option structures from `u_hid.h`, config items, configfs attributes, and refcounts guarded by `opts->lock`.

Concurrency and blocking behavior depend on spinlocks, wait queues, a dedicated workqueue for GET_REPORT, and list management for completed OUT requests and cached reports. Userspace access uses `copy_to_user`, `copy_from_user`, and `put_user`.

## Integration Points

- USB composite calls the HID function hooks: bind, unbind, set_alt, disable, setup, and free.
- Configfs users configure HID subclass, protocol, report descriptor, report length, interrupt interval, and OUT-endpoint mode before binding.
- Userspace opens `/dev/hidgN` to exchange HID reports and issue GET_REPORT ioctls.
- The host interacts through HID class control requests and interrupt endpoints.
- The global `hidg` class and character-device major/minor allocation are shared across all HID gadget instances in this file.

## Risks

`GET_REPORT` has a complex lifetime. The workqueue uses `hidg->get_req`, cached report entries, timeout-driven fallback, and ep0 queuing under `get_report_spinlock`. Disable can free `get_req` while work is pending, so the null checks and lock ordering are important.

The write path uses a single reusable IN request and `write_pending` as flow control. Races between `f_hidg_write()`, endpoint disable, and request completion can produce shutdown or retry behavior; edits must preserve locking around `hidg->req` and `write_pending`.

The interrupt OUT read path can return partial reports and reinsert request-list entries. It must avoid freeing a request while userspace is copying outside the spinlock, and must correctly requeue only fully consumed requests.

`hidg_ssreport_complete()` reallocates and replaces `set_report_buf` under the read spinlock. Multiple SET_REPORT completions before userspace reads overwrite the latest buffered report rather than queueing a history, which appears intentional but is an ABI behavior to preserve.

Static descriptor objects are patched during bind. Multiple simultaneous instances could be sensitive to shared descriptor mutation patterns unless the composite core copies assigned descriptors as expected. Any change to descriptor setup should account for the file's use of global descriptor templates.

## Test and Build Signals

Build coverage should include the HID gadget function, configfs gadget support, character-device support, and compat ioctl when `CONFIG_COMPAT` is enabled.

Functional tests should create configfs HID functions with and without an interrupt OUT endpoint, set report descriptors and lengths before binding, verify `/dev/hidgN` appears with the `dev` attribute, and confirm the host receives reports written by userspace. OUT endpoint mode should test queued OUT reports, partial userspace reads, nonblocking reads, endpoint disable while a read waits, and request requeueing after full consumption.

Control-report tests should run without an OUT endpoint and verify `SET_REPORT` delivery through reads. GET_REPORT tests should cover immediate cached responses, userspace-required responses via ioctl, timeout fallback to zero or latest cached report, poll `EPOLLPRI`, and disable/unbind during a pending GET_REPORT.

Descriptor tests should check full/high/super-speed descriptors, default interval values, user-set interval propagation, report descriptor retrieval by the host, and boot protocol `GET_PROTOCOL`/`SET_PROTOCOL` behavior.

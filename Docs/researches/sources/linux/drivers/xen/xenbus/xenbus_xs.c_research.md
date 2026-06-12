# Research: sources/linux/drivers/xen/xenbus/xenbus_xs.c

## Purpose
Implements the kernel-side Xenstore XS client used by xenbus. It sends Xenstore requests through the lower xenbus communication queue, provides exported helpers for directory/read/write/remove/transactions, and owns watch registration and delivery.

## Important APIs/data structures
Key exported APIs are `xenbus_directory`, `xenbus_exists`, `xenbus_read`, `xenbus_write`, `xenbus_rm`, `xenbus_transaction_start`, `xenbus_transaction_end`, `xenbus_scanf`, `xenbus_read_unsigned`, `xenbus_printf`, `xenbus_gather`, `register_xenbus_watch`, `unregister_xenbus_watch`, `xs_suspend`, `xs_resume`, `xs_suspend_cancel`, `xs_init`, and `xenbus_dev_request_and_reply`. Important state includes `xs_state_lock`, `xs_state_users`, `xs_suspend_active`, `xs_request_id`, the `watches` list, `watch_events` list, `xs_watch_rwsem`, and the xenwatch thread mutex/waitqueue.

## Control flow
Normal requests allocate or receive an `xb_req_data`, fill an `xsd_sockmsg`, enter the suspend-protected critical region, queue on `xb_write_list`, and wait for a reply. Replies are decoded by `xs_wait_for_reply`, which maps `XS_ERROR` bodies through `get_error`. Watch messages are validated as two strings, matched back to the pointer token in the registered watch list, queued, and later invoked by `xenwatch_thread`. Suspend blocks new kernel transactions, quiesces reply/watch handling, reinitializes comms on resume, and re-registers watches.

## Dependencies
Depends on Linux kthreads, waitqueues, spinlocks, mutexes, rwsems, krefs, reboot notifiers, and Xen headers for `xsd_sockmsg`, `xenbus_transaction`, and domain type checks. It also depends on sibling xenbus internals from `xenbus.h`, especially `xb_init_comms`, `xb_write_list`, `xb_waitq`, `xs_reply_list`, and response/write locks.

## Integration points
This is the central Xenstore interface consumed by Xen frontend/backend drivers and by the xenbus device file path. It exports GPL symbols for most high-level Xenstore operations and non-GPL `xenbus_dev_request_and_reply` for device request plumbing. Reboot notification prevents shutdown hangs by waking waiters whose Xenstore peer may be gone.

## Risks
Concurrency and lifetime are the main hazards: transaction accounting must match start/end replies, watch callbacks must not race unregister, request references must survive queue handoff, and suspend must not leave users blocked. Token strings encode kernel pointers, so malformed or stale watch events must be rejected. Memory returned from read/directory helpers is kmalloc-owned and callers must free it.

## Test/build signals
Build coverage comes from `CONFIG_XENBUS`/xenbus objects that compile this file and from exported-symbol users. Runtime signals include Xenstore read/write transaction success, watch callback delivery after registration, successful suspend/resume watch restoration, and no blocked Xenstore waiters during reboot or shutdown.

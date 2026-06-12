# Research: sources/linux/net/bluetooth/hidp/core.c

## Purpose

`core.c` implements the Bluetooth HIDP protocol session layer. It creates and tracks HIDP sessions from paired L2CAP control and interrupt sockets, translates HIDP frames into Linux input or HID reports, sends HIDP control/interrupt messages, manages idle timers, registers HID/input devices, and exposes connection add/delete/query operations used by the HIDP socket ioctl layer.

## Important APIs and Data Structures

- Global session state uses `hidp_session_sem`, `hidp_session_wq`, and `hidp_session_list`.
- `struct hidp_session` from `hidp.h` is the central object: it stores sockets, L2CAP connection/user, transmit queues, HID/input devices, report descriptor, report wait state, keys/LED state, timer, thread, flags, and reference count.
- `hidp_connection_add()`, `hidp_connection_del()`, `hidp_get_connlist()`, and `hidp_get_conninfo()` are the exported core APIs consumed by `sock.c`.
- `hidp_send_ctrl_message()` and `hidp_send_intr_message()` queue outbound HIDP frames to control or interrupt channels.
- `hidp_recv_ctrl_frame()` and `hidp_recv_intr_frame()` parse inbound HIDP headers and dispatch handshakes, HID control, and data reports.
- HID low-level callbacks are provided through `hidp_hid_driver`, including `.parse`, `.raw_request`, and `.output_report`.
- Boot protocol fallback uses `hidp_keycode`, `hidp_input_event()`, and `hidp_input_report()` to report keyboard, mouse, and LED events via the input subsystem.

## Control Flow

Userspace adds a connection through `hidp_connection_add()` with already-connected control and interrupt L2CAP sockets. The function verifies both sockets are L2CAP, point at the same source/destination pair, are connected, and do not already have a session. It then obtains the L2CAP connection, allocates a `hidp_session`, initializes HID or input devices from the request, and registers an L2CAP user.

The L2CAP user probe path starts the session. `hidp_session_probe()` rejects duplicate sessions, registers boot input devices immediately, starts the kernel thread synchronously, schedules asynchronous HID registration when needed, takes the list reference, and links the session into `hidp_session_list`.

The per-session thread installs waiters on both sockets, starts the idle timer, notifies startup, and runs `hidp_session_run()`. The run loop exits on termination or socket disconnect, drains inbound interrupt and control skb queues, linearizes skbs before parsing, sends queued outbound frames, and sleeps on `hidp_session_wq`.

Inbound control frames can complete pending raw report operations, ACK output reports, request soft reset on fatal handshakes, or terminate on virtual cable unplug. Inbound interrupt input data updates the idle timer and is delivered to boot input and/or HID core. Raw report get/set operations serialize through `report_mutex` and wait on `report_queue`.

Deletion either sends a virtual cable unplug control message or unregisters the L2CAP user. Removal terminates the thread asynchronously, cancels pending device registration work, unregisters HID/input devices, removes the session from the list, and drops the list reference. The thread also unregisters its own L2CAP user on internal shutdown to avoid lingering sessions.

## Dependencies

- Linux kernel facilities: krefs, kthreads, workqueues, wait queues, timers, mutexes, socket/file refs, skbs, input subsystem, HID subsystem, and user copy helpers.
- Bluetooth core and L2CAP APIs: `bt_sock`, `l2cap_chan`, `l2cap_conn`, `l2cap_user`, address helpers, L2CAP socket internals, and Bluetooth debug logging.
- HID APIs: `hid_allocate_device()`, `hid_parse_report()`, `hid_add_device()`, `hid_destroy_device()`, `hid_input_report()`, `hid_ignore()`, and `struct hid_ll_driver`.
- Input APIs: `input_allocate_device()`, `input_register_device()`, `input_report_key()`, `input_report_rel()`, `input_sync()`, and LED event handling.

## Integration Points

- `sock.c` calls the exported add/delete/list/info functions from ioctl handling.
- `hidp.h` provides protocol constants, ioctl request structs, session layout, and socket init/cleanup declarations.
- L2CAP integration is through `l2cap_register_user()` and `l2cap_unregister_user()`, allowing the session to track the underlying HCI connection.
- HID integration registers real `hid_device` instances when a report descriptor is supplied; otherwise boot protocol devices are exposed through the input subsystem.
- Module init/exit in this file call `hidp_init_sockets()` and `hidp_cleanup_sockets()`, making socket registration part of module lifetime.

## Risks

- Session lifetime is shared by userspace files, L2CAP connection references, global list references, the kthread, and device subsystem refs. Incorrect ordering can leak sessions or use freed sockets/devices.
- The session removal path intentionally avoids waiting synchronously for the thread because HCI locks may be held by the caller. Changing that can introduce deadlocks.
- Raw report waits use fixed timeouts and shared session state; failure to clear wait flags or free `report_return` would block future requests or leak skbs.
- HIDP frame parsing assumes the first byte header exists before `skb_pull()`. Upstream socket paths are expected to deliver valid frames, but malformed short skbs are a sensitive boundary.
- Idle timeout forcibly sets socket errors and terminates because the user API cannot deliver idle events separately.
- Boot protocol key mapping logs unknown scancodes but otherwise drops them; unusual keyboards may not map cleanly.

## Test and Build Signals

- Build requires `CONFIG_BT_HIDP`, BR/EDR Bluetooth, L2CAP, HID, and input support.
- Runtime smoke tests should add and remove a HIDP connection through the HIDP socket ioctls using paired control/interrupt sockets, then confirm a HID device or boot input device appears and disappears cleanly.
- Input tests should cover keyboard reports, mouse reports, LED output events, HID raw GET_REPORT and SET_REPORT, output reports over interrupt channel, virtual cable unplug, idle timeout, and socket disconnect.
- Failure signals include leaked kthreads named `khidpd_*`, stuck sessions in `HIDPGETCONNLIST`, report timeouts, missing `module_put_and_kthread_exit()`, unbalanced L2CAP refs, or HID/input unregister warnings.

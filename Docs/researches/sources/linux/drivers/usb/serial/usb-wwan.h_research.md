# Research: sources/linux/drivers/usb/serial/usb-wwan.h

## Purpose
`usb-wwan.h` declares the shared helper interface and private state used by USB serial mobile broadband drivers. It provides common data structures and callback prototypes for WWAN-style USB serial ports that use multiple queued bulk URBs, modem-control state, delayed writes during suspend, and optional CDC control-line setup.

## Important APIs/data structures
The header declares exported helper functions such as `usb_wwan_open()`, `usb_wwan_close()`, `usb_wwan_write()`, `usb_wwan_write_room()`, `usb_wwan_chars_in_buffer()`, `usb_wwan_tiocmget()`, `usb_wwan_tiocmset()`, `usb_wwan_dtr_rts()`, `usb_wwan_port_probe()`, `usb_wwan_port_remove()`, and PM helpers when `CONFIG_PM` is enabled.

Constants define the queue depth and buffer sizes: `N_IN_URB`, `N_OUT_URB`, `IN_BUFLEN`, and `OUT_BUFLEN`. `struct usb_wwan_intf_private` stores suspend lock/state, `use_send_setup`, `use_zlp`, in-flight write count, open-port count, and a generic private pointer. `struct usb_wwan_port_private` stores input/output URB arrays, buffers, an output busy bitmask, delayed URB anchor, modem signal states, and per-URB transmit start times.

## Control flow
This header has no executable control flow, but it defines the contract implemented in `usb_wwan.c` and consumed by WWAN subdrivers. Subdrivers allocate `usb_wwan_intf_private` during attach/startup, set feature flags, then wire these helpers into their `struct usb_serial_driver` callbacks.

## Dependencies
The declarations depend on `struct usb_serial`, `struct usb_serial_port`, `struct tty_struct`, `struct urb`, `struct usb_anchor`, `spinlock_t`, and `pm_message_t` types from the Linux USB, tty, and PM subsystems. The header is not standalone; it is meant to be included after relevant kernel headers.

## Integration points
The header is the ABI between common WWAN helper code and individual USB serial modem drivers. It standardizes how a subdriver stores per-interface and per-port private data and how it delegates tty operations to the shared implementation.

## Risks
The structures expose fields directly, so subdrivers and helper code must coordinate locking conventions carefully. The header comments show modem input and output signal state, but not all fields have explicit lock ownership. `N_IN_URB`, `N_OUT_URB`, and buffer sizes are compile-time policy, so changing them affects memory use and throughput for all helper users.

## Test/build signals
Build validation is mainly compile-time: all helper prototypes must match `usb_wwan.c`, PM prototypes must be visible only under `CONFIG_PM`, and subdrivers must allocate state matching these structures. Runtime signals are indirect through helper users: successful port probe/remove, queued bulk I/O, modem-control ioctls, suspend-delayed writes, resume resubmission, and optional zero-length-packet behavior.

# Research: sources/linux/drivers/usb/serial/sierra.c

## Purpose
`sierra.c` implements the USB serial driver for Sierra Wireless USB modems. It handles both older multi-port modem layouts and composite modem interfaces, including product/interface filtering, high-memory URB allocation for selected interfaces, optional NMEA enablement, modem-control signaling, and power-management-aware delayed write submission.

## Important APIs/data structures
The main driver object is `sierra_device`, a `struct usb_serial_driver` with custom `probe`, `calc_num_ports`, `attach`, `release`, `port_probe`, `port_remove`, `open`, `close`, `write`, `write_room`, `chars_in_buffer`, `tiocmget`, `tiocmset`, `dtr_rts`, interrupt-read, suspend, and resume callbacks. `id_table` contains Sierra-specific USB device IDs plus interface-driver-info flags used by `sierra_probe()`.

`struct sierra_intf_private` tracks suspend state, in-flight writes, and open-port count under `susp_lock`. `struct sierra_port_private` tracks per-port modem signal state, active and delayed URB anchors, outstanding write URBs, high- or low-memory URB counts, and an array of input URBs. `struct sierra_iface_list` identifies interfaces that should get high-memory URB counts or be ignored for Direct IP devices.

## Control flow
`sierra_probe()` filters Direct IP non-serial interfaces and rejects unsupported interface numbers based on driver-info lists. `sierra_calc_num_ports()` derives port count from endpoint descriptors and interface layout. `sierra_startup()` allocates interface-private state, sends the vendor power-state request to D0, and enables NMEA streaming when the module parameter requests it. `sierra_port_probe()` allocates port-private state and selects normal or high-memory URB counts.

`sierra_open()` allocates `num_in_urbs` read URBs for the port's bulk-in endpoint, clears the halt condition, submits read URBs, enables remote wakeup on first open, and balances the USB serial core's autopm get. `sierra_write()` allocates a fresh URB and transfer buffer per write up to `MAX_TRANSFER`, enforces a per-port outstanding-URB limit, takes an async autopm reference, anchors the URB to `active` or `delayed` depending on suspend state, and submits it. `sierra_outdat_callback()` frees the per-write buffer, drops autopm and in-flight counters, decrements outstanding URBs, and wakes tty writers.

Read data arrives in `sierra_indat_callback()`, which pushes bulk payloads to the tty flip buffer and resubmits the URB unless the status is fatal. Interrupt status arrives in `sierra_instat_callback()`, which decodes control notifications, updates CTS/DSR/DCD/RI, and hangs up the tty when DCD drops. `sierra_close()` removes delayed URBs, stops RX, kills active writes, frees input URBs, and updates remote wakeup. Suspend blocks autosuspend while writes are in flight, marks the interface suspended, and kills read/write URBs; resume submits delayed writes and restarts RX for initialized ports.

## Dependencies
This driver depends on USB control messaging, USB autosuspend APIs, USB anchors, tty flip-buffer and hangup APIs, and the USB serial core. It uses product/interface metadata from the local `id_table` and generic kernel helpers such as `usb_autopm_get_interface_async()`, `usb_anchor_urb()`, `usb_get_from_anchor()`, and `tty_port_initialized()`.

## Integration points
The USB serial core calls `sierra_device` callbacks for all tty lifecycle operations. `sierra_send_setup()` exposes tty modem-control state to devices using a CDC-style `SET_CONTROL_LINE_STATE` request. The interrupt endpoint integrates device modem-status notifications with tty carrier handling. Power management integrates with the core's `usb_serial_suspend()` and `usb_serial_resume()` through driver-specific suspend/resume callbacks.

## Risks
Write URBs allocate memory per call, so memory pressure can directly throttle writes. `outstanding_urbs` is only an approximation for queued bytes and `chars_in_buffer()` intentionally overcounts. The high-memory interface lists are product-layout assumptions; incorrect interface classification changes buffering and can bind non-serial Direct IP interfaces. The suspend path must keep `in_flight`, anchors, and autopm references balanced or writes can be leaked, double-freed, or left busy. Modem status parsing assumes a specific interrupt packet layout.

## Test/build signals
Build signals include successful compilation with `CONFIG_PM` both enabled and disabled. Runtime validation should cover supported Sierra IDs, Direct IP interface rejection, one-port composite and multi-port devices, high-memory URB selection, NMEA module parameter behavior, DTR/RTS ioctls, DCD hangup on interrupt notification, bulk read/write stress, autosuspend while idle, autosuspend rejection while writes are in flight, and resume delivery of delayed write URBs.

# Research: sources/linux/drivers/usb/serial/navman.c

## Purpose

`navman.c` is a small USB serial driver for Navman/Talon Technology-style receive-only devices, including USB IDs `0x0a99:0x0001` and `0x0df7:0x0900`. It exposes one TTY port that reads from an interrupt-in endpoint and deliberately rejects writes because the hardware is receive-only.

## Important APIs and Data Structures

- `id_table[]`: USB match table for the supported Talon Technology and Mobile Action i-gotU devices.
- `struct usb_serial_driver navman_device`: declares one port, the open/close/write callbacks, and the interrupt read callback.
- `navman_read_int_callback()`: interrupt URB completion handler that pushes received bytes to the TTY layer and resubmits the URB.
- `navman_open()` and `navman_close()`: start and stop the interrupt-in URB.
- `navman_write()`: returns `-EOPNOTSUPP` for all write attempts.

## Control Flow

On open, `navman_open()` checks for `port->interrupt_in_urb` and submits it with `GFP_KERNEL`. There is no hardware initialization, termios programming, or modem-control handling.

When the interrupt URB completes, `navman_read_int_callback()` handles normal shutdown statuses (`-ECONNRESET`, `-ENOENT`, `-ESHUTDOWN`) by returning. Other nonzero statuses are logged and then the URB is resubmitted. Successful completions are debug-dumped, copied into the TTY flip buffer when `actual_length` is nonzero, and pushed upward. The callback then resubmits the same interrupt URB with `GFP_ATOMIC`.

On close, `navman_close()` kills the interrupt URB. If user space tries to write to the TTY, `navman_write()` reports unsupported operation.

## Dependencies

- USB serial core for driver registration, port lifetime, interrupt URB ownership, and TTY dispatch.
- USB core for interrupt URB submission and cancellation.
- TTY flip-buffer APIs for receive delivery.
- Kernel logging/debug helpers and standard USB error statuses.

## Integration Points

- The driver registers through `module_usb_serial_driver(serial_drivers, id_table)` and exports USB modaliases with `MODULE_DEVICE_TABLE`.
- The only active data path is the usb-serial interrupt-in URB assigned to the port.
- User-facing integration is a read-only TTY. Writes return an error rather than being silently dropped.

## Risks

- The TODO notes that termios should probably clear echo-related flags because the device cannot transmit echoed characters.
- If a device has no interrupt-in URB, open succeeds with no submitted receive path because `result` remains zero.
- Non-shutdown interrupt errors are logged but followed by immediate resubmission, which may repeat quickly for persistent endpoint faults.
- There is no custom modem-control, baud, or line-status support, which is appropriate for a receive-only device but may surprise generic serial clients.

## Test and Build Signals

- Build coverage requires the USB serial Navman driver option and the usb-serial core.
- Runtime tests should verify USB ID binding, open/close URB submission and cancellation, delivery of interrupt payloads to the TTY, unsupported write behavior, and disconnect while open.
- A useful negative test is an interrupt URB completion with nonzero error status, confirming shutdown statuses stop resubmission and other errors are retried.

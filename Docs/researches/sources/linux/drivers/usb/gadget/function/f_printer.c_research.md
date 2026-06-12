# Research: sources/linux/drivers/usb/gadget/function/f_printer.c

## Purpose

`f_printer.c` implements a USB printer class gadget function with a user-space character-device backend. It presents a bidirectional printer interface with bulk IN and OUT endpoints, handles the printer class control requests for IEEE-1284 device ID, port status, and soft reset, and exposes `/dev/g_printerN` so user space can read data sent by the host and write printer responses.

## Important APIs/Data Structures

`struct printer_dev` is the main state object. It stores endpoint pointers, the active interface number, kref lifetime, char-device state, printer status/reset flags, request queues for free/active/completed RX and TX requests, the current partially consumed RX request, wait queues for blocking I/O and flush, queue length, a pointer to the configfs PNP string, and the embedded `usb_function`.

Endpoint descriptors cover full-speed, high-speed, and super-speed bulk IN/OUT pairs. `ep_desc()` selects descriptors by current gadget speed. `printer_req_alloc()` and `printer_req_free()` allocate requests and `USB_BUFSIZE` buffers. `printer_io_operations` implements open, read, write, fsync, poll, ioctl, release, and noop llseek. Configfs options are `pnp_string` and `q_len`, while global minor allocation uses `printer_ida`, `gprinter_setup()`, and `gprinter_cleanup()`.

## Control Flow

`gprinter_alloc_inst()` initializes configfs options, sets the default queue length, registers the class and char-device region on first use, and allocates a minor. `gprinter_alloc()` creates a `printer_dev`, links it to the selected minor and option storage, initializes locks/lists/wait queues, and installs composite callbacks.

`printer_func_bind()` allocates the interface ID, autoconfigures bulk endpoints, patches high/super-speed endpoint addresses, assigns descriptors, preallocates TX and RX requests, creates the device node `g_printer%d`, and registers the cdev. `printer_func_set_alt()` calls `set_interface()`, which resets any old interface, enables endpoints with speed-specific descriptors, and marks the interface active. Disable calls `printer_reset_interface()`.

Read-side flow queues free OUT requests via `setup_rx_reqs()`, waits for `rx_complete()` to move completed requests to `rx_buffers`, copies to user space, and preserves partial request state in `current_rx_req/current_rx_bytes/current_rx_buf`. Write-side flow waits for free TX requests, copies from user space, queues IN requests, and relies on `tx_complete()` to return requests and wake writers or flush waiters. `printer_func_setup()` handles class requests: `GET_DEVICE_ID` returns the PNP string with a two-byte length prefix, `GET_PORT_STATUS` returns `printer_status`, and `SOFT_RESET` disables/re-enables endpoints while returning queued requests to free lists.

## Dependencies

This file depends on USB composite/gadget APIs, Linux char-device and device-class infrastructure, configfs, IDA minor allocation, user-copy helpers, wait queues, list management, and `linux/usb/g_printer.h` status/ioctl definitions. It also depends on `u_printer.h` for option types.

## Integration Points

The function registers as `printer` through `DECLARE_USB_FUNCTION_INIT()`. It integrates with configfs through `pnp_string` and `q_len`, with the Linux device model through class `usb_printer_gadget`, and with user space through `/dev/g_printerN` file operations. At USB level it integrates through interface descriptors, class control request matching via `gprinter_req_match()`, setup handling, set-alt, disable, unbind, and free callbacks.

## Risks

The driver has complex request-list ownership across interrupt completions, blocking file operations, reset, disable, and unbind. A notable risk area is `printer_soft_reset()`, where active RX list handling must move requests from the correct list while endpoints are being reset. User-space copies happen outside the spinlock, so reset and disconnect races are mediated by `reset_printer` and interface checks. `pnp_string` memory is owned by configfs options while `printer_dev` only keeps a pointer-to-pointer, so lifetime ordering matters. Queue length is user configurable before binding, and very large values increase memory consumption.

## Test/Build Signals

Build signals include successful compilation with USB gadget printer support, char-device APIs, and configfs option types. Runtime tests should create a printer configfs function, verify `/dev/g_printerN` creation, enumerate as USB printer class protocol 2, issue `GET_DEVICE_ID`, `GET_PORT_STATUS`, and `SOFT_RESET`, and exercise blocking and nonblocking read/write/poll/fsync. Teardown tests should confirm no WARNs for active request lists on unbind and that class/major registration is released when the last instance is freed.

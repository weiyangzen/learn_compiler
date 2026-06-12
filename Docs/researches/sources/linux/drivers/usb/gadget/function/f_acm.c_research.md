# Research: sources/linux/drivers/usb/gadget/function/f_acm.c

## Purpose
`f_acm.c` implements the USB CDC Abstract Control Model serial function. It wraps the generic gadget serial library with CDC ACM descriptors, line coding/control requests, interrupt notifications, configfs attributes, and composite-function lifecycle callbacks.

## Important APIs and Data Structures
- `struct f_acm` embeds `struct gserial`, stores control/data interface IDs, port number, interface protocol, notification endpoint/request, line coding, handshake bits, serial state, and notification locking state.
- Descriptor tables define CDC IAD, control interface, data interface, CDC header/call-management/ACM/union descriptors, full/high/super-speed bulk endpoints, and interrupt notification endpoint.
- `acm_setup()` handles CDC class requests: `SET_LINE_CODING`, `GET_LINE_CODING`, `SET_CONTROL_LINE_STATE`, and `SEND_BREAK`.
- `acm_set_alt()` activates/reset the control notification endpoint or data endpoints and connects the `gserial` port.
- `acm_cdc_notify()`, `acm_notify_serial_state()`, and `acm_cdc_notify_complete()` serialize CDC `SERIAL_STATE` notifications.
- Configfs instance handling uses `struct f_serial_opts`, exposes `port_num`, `protocol`, and optional `console`, and registers via `DECLARE_USB_FUNCTION_INIT(acm, ...)`.

## Control Flow
- `acm_alloc_instance()` allocates serial options, reserves a `gserial` line, initializes configfs metadata, and defaults protocol to `USB_CDC_ACM_PROTO_AT_V25TER`.
- `acm_alloc_func()` allocates one function, installs gserial callbacks, copies option values under lock, and wires composite callbacks.
- `acm_bind()` attaches strings, allocates two interface IDs, patches CDC descriptors, autoconfigures IN/OUT/NOTIFY endpoints, allocates a notification request, mirrors endpoint addresses into HS/SS descriptors, and calls `usb_assign_descriptors()`.
- During enumeration, `acm_setup()` queues EP0 responses for class requests; SET_LINE_CODING changes completion to `acm_complete_set_line_coding()`.
- Activation through SET_INTERFACE/SET_CONFIGURATION calls `acm_set_alt()`, which configures endpoints for current speed and connects `gserial` on the data interface.
- TTY open/close/break callbacks update `serial_state` and send or defer notifications depending on notification request availability.
- `acm_disable()` disconnects the serial port and disables notify; unbind frees descriptors and the notify request; free releases the function and decrements instance count.

## Dependencies
- Uses USB gadget/composite APIs, `u_serial.h` generic serial support, kernel allocation/cleanup helpers, configfs APIs via function instance types, and CDC descriptor/request constants.
- Relies on composite helpers for string attachment, interface IDs, endpoint autoconfiguration, speed-specific endpoint setup, and descriptor ownership.
- Depends on `gserial_alloc_line()`, `gserial_connect()`, `gserial_disconnect()`, `gserial_suspend()`, `gserial_resume()`, and request allocation helpers.

## Integration Points
- Available as configfs function name `acm.INSTANCE` and as a composite USB function named `"acm"`.
- Presents two interfaces to the host: CDC communication/control and CDC data, grouped by an interface association descriptor.
- Integrates with host CDC ACM drivers as a serial port and with kernel gadget serial as a TTY-backed data path.
- The optional console attribute integrates with `CONFIG_U_SERIAL_CONSOLE`.

## Risks
- Descriptor templates are static and patched during bind; per-instance descriptor copies reduce but do not eliminate the need for careful bind ordering.
- Notification request ownership is protected by a local spinlock because completion and tty callbacks can race.
- Data flow currently does not enforce host DTR despite tracking `SET_CONTROL_LINE_STATE`.
- Invalid or short `SET_LINE_CODING` control transfers halt EP0.
- `protocol` cannot be changed while instances exist; configfs returns `-EBUSY`.

## Test/Build Signals
- Build with `CONFIG_USB_F_ACM` and `CONFIG_USB_U_SERIAL`; optionally cover `CONFIG_U_SERIAL_CONSOLE`.
- Runtime tests should create `acm.*` through configfs, bind, verify descriptors with two interfaces and one interrupt endpoint, open the host serial device, set baud/line coding, toggle DTR/RTS, send break, and transfer data both ways.
- Suspend/resume and disable/unbind should disconnect and reconnect without stale notification requests or leaked serial lines.

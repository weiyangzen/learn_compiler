# Research: sources/linux/drivers/usb/serial/metro-usb.c

## Purpose
This file implements the usb-serial driver for Metrologic Instruments USB-POS scanners/adapters. It supports bidirectional and unidirectional product ids, interrupt-in data reception, optional interrupt-out open/close commands for unidirectional mode, simple DTR/RTS modem-control requests, and tty throttling.

## Important APIs/Data Structures
- `struct metrousb_private` stores a spinlock, a throttled flag, and cached modem `control_state`.
- `metrousb_is_unidirectional_mode()` checks whether the product id is the unidirectional model.
- `metrousb_calc_num_ports()` validates that unidirectional devices expose an interrupt-out endpoint before exposing one serial port.
- `metrousb_send_unidirectional_cmd()` sends `UNI_CMD_OPEN` or `UNI_CMD_CLOSE` through the interrupt-out endpoint for unidirectional devices.
- `metrousb_set_modem_ctrl()` sends a vendor control request to update DTR/RTS state.
- `metrousb_device` registers open, close, read interrupt, port probe/remove, throttle/unthrottle, and tiocmget/tiocmset callbacks.

## Control Flow
Port probe allocates private state and initializes the lock. Open clears cached modem/throttle state, clears halt on the interrupt-in pipe, fills and submits the interrupt-in URB with `metrousb_read_int_callback()`, then sends the unidirectional open command if needed. Close kills the interrupt-in URB and sends the unidirectional close command.

The read callback validates URB status, pushes any received bytes into the tty flip buffer, checks the throttled flag, and resubmits the interrupt-in URB unless throttled or terminated. `metrousb_throttle()` sets the throttled flag so the callback stops resubmitting. `metrousb_unthrottle()` clears the flag and submits the interrupt-in URB again. `tiocmset` updates cached RTS/DTR bits under lock and calls `metrousb_set_modem_ctrl()`; `tiocmget` returns the cached state.

## Dependencies
The driver depends on usb-serial, tty flip buffers, interrupt URBs, spinlocks, and basic USB control/interrupt message APIs. It uses fixed Metrologic vendor/product ids and vendor request constants defined in the file.

## Integration Points
`module_usb_serial_driver(serial_drivers, id_table)` binds the driver to Focus/Metrologic ids. The usb-serial core calls `.calc_num_ports` before port creation, which is important for validating unidirectional endpoint requirements. User-space integration is a tty stream of scanner/POS bytes plus simple modem-control ioctls.

## Risks
- `metrousb_set_modem_ctrl()` computes an `mcr` value but sends `control_state` as the USB request value, so the debug value and wire value differ; this may be intentional historical behavior or a bug risk.
- Unidirectional mode requires an interrupt-out endpoint; missing endpoint detection prevents binding but variant descriptors must be correct.
- Throttling relies on not resubmitting the interrupt-in URB; races between callback and unthrottle can produce submit errors if the URB is already active.
- There is no termios support, so baud/parity settings from tty users are ignored.
- Read data is accepted wholesale from interrupt packets without higher-level framing validation.

## Test/Build Signals
Build validation is successful module compilation with usb-serial APIs. Runtime validation should cover all product ids, unidirectional endpoint validation, open/close commands, interrupt-in data delivery, throttle/unthrottle resubmission behavior, DTR/RTS set/clear and cached `tiocmget`, failure paths for missing interrupt-out endpoints, and disconnect while a read URB is active.

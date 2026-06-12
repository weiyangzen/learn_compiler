# Research: sources/linux/drivers/usb/serial/whiteheat.c

## Purpose
This file implements the USB serial driver for ConnectTech WhiteHEAT adapters. It handles both the pre-renumeration firmware-loader USB identity and the post-firmware four-port serial identity. The driver downloads firmware to devices that appear with the fake product ID, rejects binding to that transient device after firmware load, and then exposes four TTY serial ports plus a fifth command endpoint used for firmware control messages.

## Important APIs/Data Structures
The driver registers two `usb_serial_driver` instances: `whiteheat_fake_device` for firmware download and `whiteheat_device` for normal serial operation. `struct whiteheat_command_private` stores command-port state: a mutex, a port-running reference count, command completion status, a wait queue, and a small result buffer. `struct whiteheat_private` stores per-data-port modem-control state in `mcr`.

Firmware protocol payloads and opcodes come from `whiteheat.h`. The command path is centered on `firm_send_command()`, with wrappers such as `firm_open()`, `firm_close()`, `firm_setup_port()`, `firm_set_rts()`, `firm_set_dtr()`, `firm_set_break()`, `firm_purge()`, `firm_get_dtr_rts()`, and `firm_report_tx_done()`.

## Control Flow
`whiteheat_firmware_download()` sends `whiteheat_loader.fw` and then `whiteheat.fw` through `ezusb_fx1_ihex_firmware_download()`. Normal attach probes firmware health by sending `WHITEHEAT_GET_HW_INFO` through the command endpoint with bulk messages, then installs command-port private state and URB callbacks.

Opening a port starts the shared command read URB, sends `WHITEHEAT_OPEN`, purges RX/TX FIFOs, applies termios settings, clears data endpoint stalls, and finally delegates stream setup to `usb_serial_generic_open()`. Closing reports TX completion, sends close, closes the generic serial stream, and decrements command-port usage.

Command completion is asynchronous. `firm_send_command()` writes a command into the command-port write URB, submits it, and waits on `wait_command`. `command_port_read_callback()` classifies firmware replies as complete, failure, event, or `GET_DTR_RTS` data, wakes waiters when needed, and resubmits the read URB.

## Dependencies
The file depends on the USB serial core, TTY/termios helpers, USB bulk/control primitives, EZ-USB firmware download support, serial modem bit definitions, and the local `whiteheat.h` protocol contract. Build-time firmware names are declared through `MODULE_FIRMWARE`.

## Integration Points
The main integration surface is the `usb_serial_driver` callback table: attach/release, per-port probe/remove, open/close, termios, break control, modem get/set, throttle, and unthrottle. Runtime data is attached to `usb_serial_port` objects with `usb_set_serial_port_data()`. The driver also exports USB modalias information for both real and pre-renumeration IDs.

## Risks
`struct whiteheat_private.mcr` is explicitly noted as lacking locking, so concurrent modem-control updates can race. The command endpoint is shared by all ports, making the mutex and `port_running` accounting critical. Firmware command timeouts kill only the write URB and rely on command completion state to settle. Bad firmware, stale endpoints after reload, or missed read-URB resubmission can make all port-control operations fail.

## Test/Build Signals
Build coverage comes from compiling the USB serial driver with firmware declarations present. Useful runtime signals are firmware version logging during attach, open/close success, termios changes reaching the device, `tiocmget`/`tiocmset` behavior, break control, and resilience after module reload or device replug.

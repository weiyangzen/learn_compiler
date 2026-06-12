# Research: sources/linux/drivers/usb/serial/ipaq.c

## Purpose
This file implements a USB serial driver for many PocketPC, Windows Mobile, Smartphone, PDA sync, and related handheld modem devices historically handled by the `ipaq` driver. It binds broad vendor/product ID coverage, selects a usable bulk endpoint pair on composite devices, resets the active USB configuration during attach, and sends a retrying class/vendor-style control request on open to make the device begin its sync conversation before delegating I/O to the generic USB serial path.

## Important APIs and Data Structures
The main exported driver object is `ipaq_device`, a `struct usb_serial_driver` registered with `module_usb_serial_driver()`. It supplies `bulk_in_size` and `bulk_out_size` of 256 bytes, an `open` callback, an `attach` callback named `ipaq_startup()`, and a `calc_num_ports` callback. `ipaq_id_table` is the dominant data structure: a large USB device ID table covering Socket, HP, NEC, Microsoft, Compaq, HTC, ASUS, Dell, Motorola, Samsung, Symbol, Toshiba, and many other PDA/sync products.

The module parameters are `connect_retries`, defaulting to `KP_RETRIES` (100), and `initial_wait`, a seconds delay before attempting the open handshake.

## Control Flow
When a matching interface is inspected, `ipaq_calc_num_ports()` rejects candidates without at least one bulk IN and one bulk OUT endpoint. If multiple bulk endpoint pairs exist, it selects the second pair by moving `bulk_in[1]` and `bulk_out[1]` into index 0, matching devices that expose four endpoints and require the second pair. It then forces the endpoint counts to one each and returns one serial port.

During attach, `ipaq_startup()` requires the active configuration value to be 1, except for the noted FIXME about devices with mislabeled configurations, and calls `usb_reset_configuration()` to put the device into a known state. During open, `ipaq_open()` sleeps for `initial_wait` seconds, then repeatedly sends a USB control message with request `0x22`, request type `0x21`, value `0x1`, index `0`, and a 100 ms timeout until it succeeds or `connect_retries` is exhausted. Failure returns the last USB error; success calls `usb_serial_generic_open()` for normal bulk serial operation.

## Dependencies
The driver depends on the Linux USB serial core, USB control messaging, generic USB serial open behavior, tty types, module parameters, and kernel sleep/error APIs. It does not define a custom private data structure or custom bulk callbacks; it relies on the core/generic implementation once the device has been woken up.

## Integration Points
The huge ID table is the binding surface for legacy handheld devices. `calc_num_ports()` integrates with USB serial endpoint discovery to prevent binding unusable composite interfaces and to select the correct endpoint pair on devices with extra endpoints. `ipaq_startup()` integrates with USB configuration management, and `ipaq_open()` integrates a device-specific wake-up handshake before generic tty I/O begins.

## Risks
The broad ID table can match composite devices where only some interfaces are appropriate; endpoint filtering is deliberately simple and may not catch every invalid interface. Requiring configuration value 1 can reject devices that otherwise might work, and the code itself notes a known exception family. `ipaq_open()` can block for a long time because it combines `initial_wait`, up to `connect_retries` attempts, and one-second sleeps between failed attempts. The wake-up control message is empirically derived, so devices may differ in behavior even when IDs match.

## Test and Build Signals
Build signals include successful registration against the USB serial core without custom private state. Runtime signals include correct binding only to interfaces with bulk IN/OUT endpoints, second endpoint-pair selection on four-endpoint devices, successful configuration reset during attach, open retries visible in timing/error behavior when the control message fails, and generic bulk serial I/O after the wake-up control transfer succeeds. Negative coverage should include devices with missing endpoints, unexpected active configuration values, and exhausted retry loops.

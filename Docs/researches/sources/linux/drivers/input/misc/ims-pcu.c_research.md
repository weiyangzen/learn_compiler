# Research: sources/linux/drivers/input/misc/ims-pcu.c

## Purpose

This file implements the IMS Passenger Control Unit USB driver. It handles a CDC-ACM-like USB device with separate control and data interfaces, decodes a framed command protocol, exposes button and optional gamepad input devices, registers a keyboard backlight LED, provides sysfs attributes for device metadata and OFN sensor configuration, and supports firmware update through a bootloader protocol.

## Important APIs/Data Structures

`struct ims_pcu` is the central state object. It stores USB interfaces/endpoints/URBs/buffers, command framing state, command completion state, metadata fields, firmware update state, optional gamepad, buttons, and backlight LED state. `struct ims_pcu_buttons`, `struct ims_pcu_gamepad`, and `struct ims_pcu_backlight` represent the exported input and LED devices.

The protocol uses `STX`, `ETX`, and `DLE` framing with a one-byte checksum, an incrementing `ack_id`, and expected response codes. Important command helpers are `ims_pcu_send_command()`, `__ims_pcu_execute_command()`, and `__ims_pcu_execute_bl_command()`. Firmware update uses Intel HEX helpers (`request_ihex_firmware()`, `ihex_validate_fw()`, `ihex_next_binrec()`) and bootloader commands for erase, program, verify, and launch.

## Control Flow

Probe allocates `struct ims_pcu`, determines application versus bootloader mode from USB ID driver data, parses the CDC union descriptor to find control and data interfaces, claims the data interface, allocates URBs and buffers, starts control and bulk-in I/O, sets CDC line coding/control line state, and initializes either application mode or bootloader mode.

Incoming URBs are handled by `ims_pcu_irq()`, which calls `ims_pcu_process_data()` for the bulk input URB and resubmits the URB. The parser looks for STX, handles DLE escaping, checks packet length and checksum at ETX, then dispatches to `ims_pcu_handle_response()`. Button event packets report buttons and optional gamepad state if setup is complete; command responses complete `cmd_done` when response code and ack match.

Application mode queries device info, firmware version, bootloader version, reset reason, and device ID. Valid device IDs select keymaps and gamepad availability; the driver then registers backlight, button input, and optional gamepad input. Bootloader mode queries firmware address range and asynchronously requests `imspcu.fw`; sysfs-triggered updates either flash directly in bootloader mode or switch application devices into bootloader mode.

Disconnect stops URBs, waits for async firmware work in bootloader mode, destroys input/LED devices in application mode, frees buffers, and frees state. Suspend stops I/O on the control interface; resume restarts I/O and line setup.

## Dependencies

The driver depends on USB core, USB CDC descriptors/control requests, input core, LED class, firmware loader, Intel HEX parser, completions, mutexes, unaligned access helpers, and sysfs attribute groups.

## Integration Points

USB IDs `04d8:0082` and `04d8:0083` bind application and bootloader modes. The driver creates sysfs groups on the USB interface for metadata, firmware update, reset, firmware status, and OFN configuration. Userspace sees button input, optional gamepad input, and an LED class device named like `pcuN::kbd_backlight`.

## Risks

The packet parser must recover from unexpected STX, DLE escape state, long packets, and checksum errors without desynchronizing command completions. Command execution serializes through `cmd_mutex`; sysfs paths and LED callbacks depend on that mutex to avoid overlapping protocol exchanges. Firmware update divides record addresses by two because of device-specific firmware format quirks, then verifies only records within the advertised application range. Buffer cleanup contains a suspicious `usb_free_coherent()` size argument for `urb_in_buf` using `max_out_size` in the source, which should be reviewed if modifying this file.

## Test/Build Signals

Build requires USB, input, LED class, firmware loader, and IHEX support. Runtime validation should include CDC descriptor parsing, endpoint validation, command timeout handling, input event reporting from unsolicited button packets, LED brightness get/set, sysfs metadata updates, OFN config access hiding for PCU-B or bootloader mode, firmware update progress/status, disconnect while firmware request is pending, and suspend/resume I/O restart.

# Research: sources/linux/drivers/hid/hid-mcp2200.c

## Purpose

This file implements a Linux HID driver for the Microchip MCP2200 USB-to-GPIO bridge. It exposes the device's eight GPIO pins through gpiolib while using HID raw output reports and interrupt input reports as the transport for device commands and replies.

## Important APIs and data structures

- `struct mcp2200` is the per-device state: HID device pointer, command mutex, reply completion, cached GPIO direction/value/input bits, cached configuration bytes, a `gpio_chip`, and one 16-byte HID report buffer.
- Packed command structures model the MCP2200 protocol: `mcp_set_clear_outputs`, `mcp_configure`, `mcp_read_all`, and `mcp_read_all_resp`.
- `template_chip` defines the gpiolib operations: `.get_direction`, `.direction_input`, `.direction_output`, `.set`, `.set_multiple`, `.get`, and `.get_multiple`.
- `mcp2200_driver` registers the HID callbacks `.probe`, `.remove`, and `.raw_event`.

## Control flow

Probe allocates `struct mcp2200`, parses reports, starts HID without default connect flags, opens the HID device, initializes synchronization, binds driver data, copies the GPIO chip template, and registers the gpiochip with `devm_gpiochip_add_data`. GPIO reads call `mcp_cmd_read_all`, which sends a `READ_ALL` output report and waits up to four seconds for `mcp2200_raw_event` to complete the command. GPIO writes build `SET_CLEAR_OUTPUTS` reports and update the cached output bitmap only when the HID write returns the expected report size. Direction changes first refresh current configuration with `READ_ALL`, then send a `CONFIGURE` command, preserve cached baud/reset/alternate-option bytes, clear alternate-pin functions for GPIO-capable pins, and rewrite output values because configure resets IO outputs. Removal closes and stops HID hardware.

## Dependencies

The driver depends on HID core (`hid_parse`, `hid_hw_start`, `hid_hw_open`, `hid_hw_output_report`, raw-event callbacks), gpiolib (`struct gpio_chip`, `devm_gpiochip_add_data`), completion/mutex synchronization, and Microchip USB IDs from `hid-ids.h`.

## Integration points

The driver integrates upward as a gpiolib provider named `mcp2200`, so other kernel consumers or userspace GPIO tools can operate its pins. It integrates downward through HID raw reports rather than hid-input. Device matching is via `HID_USB_DEVICE(USB_VENDOR_ID_MICROCHIP, USB_DEVICE_ID_MCP2200)`, and `MODULE_DEVICE_TABLE(hid, ...)` makes the module autoloadable.

## Risks

The command path is serialized with one mutex and a single completion, so missed or unrelated input reports produce timeouts or `-EIO`. `mcp_get` ignores the return value from `mcp_get_multiple`, which can hide read failures from single-line consumers. Direction changes use a configure command that resets IO state, so preserving cached fields and rewriting outputs is critical. Alternate pin handling is hard-coded through `alt_pin_conf`; incorrect mapping could disable or preserve alternate functions unexpectedly.

## Test and build signals

Build visibility comes from `module_hid_driver(mcp2200_driver)`, `MODULE_DEVICE_TABLE`, GPL module metadata, and direct includes for HID and GPIO APIs. Runtime test signals would be successful HID probe/open logs, gpiochip registration, GPIO direction/value operations returning zero, and `READ_ALL` replies observed through `mcp2200_raw_event` rather than four-second timeouts.

# Research: sources/linux/drivers/input/touchscreen/melfas_mip4.c

## Purpose

This file implements an I2C driver for MELFAS MIP4 touchscreens. It queries device and firmware characteristics, reports multitouch and key events in several MIP event formats, exposes hardware/firmware metadata through sysfs, and supports firmware update through the controller bootloader.

## Important APIs/Data Structures

- `struct mip4_ts` stores the I2C client, input device, optional chip-enable GPIO, device identity strings, resolution, firmware version, event format/size, key map, wake IRQ state, and transfer buffer.
- `struct mip4_fw_version` and `struct mip4_bin_tail` describe firmware metadata.
- `mip4_i2c_xfer()` wraps two-message I2C register reads with retries.
- `mip4_query_device()` reads product, ID, IC name, firmware version, resolution, node counts, and event format.
- `mip4_interrupt()` reads packet info and packet data, then dispatches to `mip4_handle_packet()`, `mip4_report_touch()`, or `mip4_report_keys()`.
- Bootloader helpers include `mip4_bl_change_mode()`, `mip4_bl_program_page()`, `mip4_bl_verify_page()`, `mip4_flash_fw()`, and `mip4_execute_fw_update()`.

## Control Flow

Probe checks I2C support, allocates state and input, gets optional `ce` GPIO, powers the chip, queries device parameters, powers it back off, configures input ranges and multitouch slots, requests a no-auto-enable threaded IRQ, and registers input. Input open powers the chip and enables IRQ; close disables IRQ, powers off, and clears active input state.

The IRQ handler reads `EVENT_PACKET_INFO`; if the packet is not an alert, it reads `EVENT_PACKET_DATA` and walks records by `event_size`. Touch records decode slot ID, state, palm flag, X/Y, pressure, and touch-major/minor depending on event format. Key records map packet key IDs to `key_code`.

Firmware update is triggered by writing `update_fw`. The sysfs path requests the product-specific firmware name, takes the input mutex, validates the binary tail, disables IRQ or powers on the chip, enters bootloader mode, programs and verifies 512-byte pages, exits bootloader, resets and requeries the device, and refreshes input ranges.

## Dependencies

The driver depends on I2C, firmware loading, GPIO descriptors, threaded IRQs, input-mt, ACPI/OF matching, unaligned access helpers, sysfs attribute groups, and the Linux input mutex for firmware-update serialization.

## Integration Points

It binds to I2C ID `mip4_ts`, OF compatible `melfas,mip4_ts`, or ACPI ID `MLFS0000`. Sysfs exposes `fw_version`, `hw_version`, `product_id`, `ic_name`, and write-only `update_fw`. Firmware files are named from product ID as `melfas_mip4_%04X.fw`.

## Risks

Firmware update is high risk because it changes bootloader mode, writes pages, verifies reads, and must restore IRQ/power state correctly. The driver handles several event formats; unknown or corrupted firmware can produce unsupported packet formats. Key codes are stored in the input keycode array but are not populated from firmware properties in this file, so board integration must be checked. Power control is optional, which changes whether probe/open truly reset the device.

## Test/Build Signals

Build requires I2C, firmware, GPIO, input-mt, OF/ACPI as configured, and sysfs support. Runtime tests should cover probe query logs, open/close power and IRQ gating, packet format 0/1/3 touch decoding, sysfs metadata reads, suspend/resume with and without wake IRQ, and firmware update failure recovery.

# Research: sources/linux/drivers/input/mouse/elan_i2c_smbus.c

## Purpose

This file implements the SMBus transport backend for the Elan touchpad core. It adapts the same `struct elan_transport_ops` interface to SMBus byte and block transactions, including initialization, mode/calibration commands, product and geometry queries, firmware update support within SMBus block-size limits, and packet retrieval.

## Important APIs and Data Structures

The file defines SMBus command constants for hello packet, enabling, sleep, IAP password, firmware block writes, IAP reset/control/checksum, range, version, trace count, sample/product ID, resolution, packet query, baseline, and calibration result queries.

Important callbacks include `elan_smbus_initialize()`, `elan_smbus_set_mode()`, `elan_smbus_sleep_control()`, `elan_smbus_power_control()`, `elan_smbus_calibrate()`, `elan_smbus_calibrate_result()`, `elan_smbus_get_baseline_data()`, version/product/checksum queries, geometry queries, `elan_smbus_iap_get_mode()`, `elan_smbus_iap_reset()`, `elan_smbus_prepare_fw_update()`, `elan_smbus_write_fw_block()`, `elan_smbus_get_report_features()`, `elan_smbus_get_report()`, `elan_smbus_finish_fw_update()`, and `elan_smbus_get_pattern()`. They are collected in `elan_smbus_ops`.

## Control Flow

Initialization reads a five-byte hello packet and validates it against all `0x55` bytes, then sends the enable-touchpad byte command. Sleep control writes the sleep command for suspend, while wake is currently a no-op. Power control is also a no-op because this transport does not provide a separate power register.

Queries generally read SMBus block data and interpret either big-endian 16-bit values or packed bit fields. Report feature discovery disables MK area reporting for newer pattern-like packets and uses a fixed SMBus report length. Packet retrieval reads block data into the report buffer at offset 2, adjusts expected length for trackpoint report ID2, and validates the actual block length.

Firmware-update preparation checks IAP mode, writes the flash key and password sequence when starting from main mode, verifies password readback, waits for IAP transition, writes the flash key again, and resets the IC. Firmware page writes split each page into two SMBus block writes because SMBus block transfers are limited to 32 bytes, then check IAP error bits. Finish has no special handling for SMBus.

## Dependencies

The file depends on Linux I2C SMBus helpers, delays, kernel macros, endian helpers via included headers, and `elan_i2c.h`. It expects the core to select this backend only when the adapter supports byte data, block data, and I2C block SMBus functionality.

## Integration Points

`elan_smbus_ops` is selected by the core when full I2C is unavailable or disabled and SMBus functionality is sufficient. The core calls this backend through the same transport interface used by raw I2C, so differences such as no-op power control, fixed pattern value, fixed report length, and SMBus split firmware writes are hidden behind callbacks.

## Risks

The SMBus report path writes payload at an offset in the shared report buffer, so report ID offsets must stay aligned with core parsing. `get_checksum()` maps the `iap` boolean to SMBus checksum commands differently from names that may appear intuitive, so changes should be checked carefully. Firmware writes assume page sizes compatible with two 32-byte block transfers; larger page sizes would require different splitting. Wake and power controls are no-ops, which places more responsibility on enable/sleep behavior and platform power sequencing.

## Test and Build Signals

Build signals include successful compilation of `elan_smbus_ops` with all required callbacks. Runtime signals include valid hello packet detection, successful enable command, correct product/version/range/resolution queries, packet lengths matching 32 or trackpoint-specific 7-byte reports, calibration/baseline block reads, IAP password verification, split firmware page writes without IAP error bits, and suspend behavior that can sleep and resume through the core path.

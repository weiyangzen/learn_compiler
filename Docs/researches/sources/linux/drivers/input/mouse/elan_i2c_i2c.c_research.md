# Research: sources/linux/drivers/input/mouse/elan_i2c_i2c.c

## Purpose

This file implements the raw I2C transport backend for the Elan touchpad core. It translates the transport callback table from `elan_i2c.h` into little-endian register reads/writes, descriptor reads, firmware/IAP commands, report retrieval, and device parameter queries for controllers accessible through full I2C transfers.

## Important APIs and Data Structures

Low-level helpers are `elan_i2c_read_block()`, `elan_i2c_read_cmd()`, and `elan_i2c_write_cmd()`. They implement two-byte little-endian register addressing and command payloads through `i2c_transfer()`.

Transport callbacks include `elan_i2c_initialize()`, `elan_i2c_sleep_control()`, `elan_i2c_power_control()`, `elan_i2c_set_mode()`, calibration and baseline helpers, version/product/checksum queries, max/resolution/trace queries, pressure adjustment query, IAP mode/reset helpers, `elan_i2c_prepare_fw_update()`, `elan_i2c_write_fw_block()`, `elan_i2c_finish_fw_update()`, `elan_i2c_get_report_features()`, and `elan_i2c_get_report()`. They are collected in `elan_i2c_ops`.

## Control Flow

Initialization writes a reset command, waits, reads the reset acknowledgement, then reads the HID-like device descriptor and report descriptor. Product and capability queries use dedicated I2C command registers and convert little-endian or big-endian fields depending on firmware pattern. Mode setting, calibration, sleep, and power operations write command registers.

Firmware update first checks whether the device is already in IAP mode. It resets from IAP when needed, writes the IAP password, waits for mode transition, verifies IAP mode, programs IAP type for newer IC/IAP combinations, writes the password again, and verifies it by readback. Page writes prepend the IAP data register bytes, append a little-endian checksum, send the full page plus metadata, wait for flash write completion, and check page/interface error bits. Finish re-enables IRQ, issues a reset, waits for the core's firmware completion, disables IRQ again, and reads the final interrupt signal.

Report flow is simple raw `i2c_master_recv()` of the negotiated report length. Report feature discovery always enables MK area reporting and chooses legacy or high-precision report length based on pattern.

## Dependencies

The file depends on Linux I2C transfer APIs, completions, delays, IRQ enable/disable, kernel memory helpers, unaligned endian helpers, and `elan_i2c.h`. It assumes the core owns serialization, IRQ registration, sysfs, and input reporting.

## Integration Points

`elan_i2c_ops` is selected by the core when the adapter supports `I2C_FUNC_I2C`. The core calls these callbacks for all device operations after probe. Firmware finish explicitly coordinates with the core IRQ handler through `struct completion`: the transport enables IRQ so the core ISR can complete the reset wait, then disables IRQ before returning to the protected update path.

## Risks

Endian handling varies by command and firmware pattern, making version and IC-type parsing error-prone. Firmware-update page writes allocate `fw_page_size + 4` and expect the master-send length to match exactly. The finish path temporarily enables IRQs while update state is active; incorrect ordering can lose the completion or let normal reports through. Descriptor and report reads require exact lengths. Pattern 0 fallback behavior affects IAP version and IC type command selection.

## Test and Build Signals

Build signals include successful compilation of `elan_i2c_ops` with all callbacks populated. Runtime signals include descriptor reads during initialization, correct product/pattern/version fields, report lengths of 34 or 39 bytes as expected, successful IAP password and mode verification, page writes without IAP error bits, reset completion during firmware finish, and stable touch reports over raw I2C.

# Research: sources/linux/drivers/input/mouse/cyapa_gen3.c

## Purpose

This file implements Cypress APA generation 3 touchpad support for the CYAPA I2C/SMBus driver family. It covers Gen3 register access, state detection, bootloader entry/exit, firmware validation and flashing, sysfs calibration/baseline helpers, power-mode transitions, and interrupt-time touch reporting. It exports `cyapa_gen3_ops`, a `struct cyapa_dev_ops` table consumed by the common CYAPA core.

## Important APIs and Data Structures

The core data formats are `struct cyapa_touch`, `struct cyapa_reg_data`, and `struct gen3_write_block_cmd`. `struct cyapa_reg_data` is the operational report packet containing device status, button/finger state, and up to five touch records. `struct gen3_write_block_cmd` models the 78-byte bootloader row-program command with security key, big-endian block number, 64-byte payload, block checksum, and command checksum.

Important exported or ops-bound functions include `cyapa_read_block()`, `cyapa_smbus_read_block()`, `cyapa_i2c_reg_read_block()`, `cyapa_gen3_state_parse()`, `cyapa_gen3_check_fw()`, `cyapa_gen3_do_fw_update()`, `cyapa_gen3_do_operational_check()`, `cyapa_gen3_irq_handler()`, `cyapa_gen3_set_power_mode()`, `cyapa_gen3_show_baseline()`, and `cyapa_gen3_do_calibrate()`. The file maintains separate command lookup tables for I2C register offsets and SMBus encoded commands.

## Control Flow

Detection starts with `cyapa_gen3_state_parse()`, which inspects bootloader and operational register bytes to classify the device as Gen3 bootloader idle, bootloader active, bootloader busy, or operational. Operational checking handles bootloader-active devices by deactivating the bootloader, tries bootloader exit for idle devices, then switches to full-active power mode and reads query data.

Firmware update flow validates the exact Gen3 firmware image size and checksums in `cyapa_gen3_check_fw()`. The update path enters and activates the bootloader, writes application data blocks first, then writes the header/checksum blocks. Each block is formatted by `cyapa_gen3_write_fw_block()`, split into 16-byte I2C writes by `cyapa_gen3_write_buffer()`, and followed by polling bootloader status.

Runtime input flow reads `CYAPA_CMD_GROUP_DATA`, validates operational status and data-valid bits, then `cyapa_gen3_event_process()` maps touch IDs to MT slots, reports X/Y/pressure, reports configured physical buttons, and syncs the input device. Power changes read and rewrite the power-mode register and wait based on the prior scan interval; runtime suspend/resume can opportunistically poll and report touch data during that wait.

## Dependencies

The file depends on Linux I2C/SMBus helpers, input multi-touch APIs, delays, unaligned endian helpers, firmware objects, and common CYAPA declarations from `cyapa.h`. It relies on common state constants, command indices, power-mode helpers, `struct cyapa`, and `struct cyapa_dev_ops` definitions outside this file.

## Integration Points

`cyapa_gen3_ops` is the primary integration point with the common driver. The common core calls this table for firmware operations, sysfs operations, initialization, state parsing, operational checks, IRQ handling, command-response filtering, empty-output sorting, power management, and proximity control. The file also exposes generic Gen3-compatible register helpers used by the CYAPA family.

## Risks

Firmware update is sensitive to exact image size, checksum interpretation, block ordering, and bootloader timing. SMBus block reads split long reads into protocol-sized chunks, so command encoding and expected lengths are critical. State parsing uses several register heuristics, including abnormal or overwritten operational bytes; changing those conditions can break recovery paths. Touch slot assignment assumes valid Gen3 IDs in the range 1-15. Power-mode transitions intentionally wait at old scan timing, and shortening this wait can cause later commands to fail.

## Test and Build Signals

Useful build signals are successful compilation of the CYAPA mouse driver objects and no missing symbols for `cyapa_gen3_ops` or exported helpers. Runtime signals include correct detection of product IDs beginning with `CYTRA`, successful bootloader exit from idle/active states, valid sysfs baseline/calibration responses, no invalid report-state errors under touch activity, and firmware-update checksum/status success. Suspend/resume testing should watch for I2C errors around power-mode transitions.

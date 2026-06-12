# Research: sources/linux/drivers/input/mouse/cyapa_gen5.c

## Purpose

This file implements Cypress Gen5 PIP touchpad support and also supplies much of the shared PIP protocol machinery used by later generations. It handles PIP command serialization, output queue draining, Gen5 state parsing, bootloader firmware update, power management, calibration, baseline/panel-scan diagnostics, proximity, and PIP touch/button/proximity interrupt reports. It exports `cyapa_gen5_ops`.

## Important APIs and Data Structures

Important packet structures include `struct cyapa_pip_touch_record`, `struct cyapa_pip_report_data`, `struct cyapa_tsg_bin_image_head`, `struct cyapa_tsg_bin_image_data_record`, `struct pip_bl_cmd_head`, `struct pip_app_cmd_head`, and PIP bootloader packet start/end structures. The file uses `struct cyapa_pip_cmd_states` through `cyapa->cmd_states.pip` for command locking, completions, response sorting, in-progress command tracking, and power-management stage tracking.

Key APIs include `cyapa_pip_cmd_state_initialize()`, `cyapa_i2c_pip_read()`, `cyapa_i2c_pip_write()`, `cyapa_empty_pip_output_data()`, `cyapa_i2c_pip_cmd_irq_sync()`, `cyapa_sort_tsg_pip_bl_resp_data()`, `cyapa_sort_tsg_pip_app_resp_data()`, `cyapa_pip_bl_enter()`, `cyapa_pip_bl_exit()`, `cyapa_pip_bl_initiate()`, `cyapa_pip_check_fw()`, `cyapa_pip_do_fw_update()`, `cyapa_pip_set_proximity()`, `cyapa_pip_deep_sleep()`, `cyapa_pip_suspend_scanning()`, `cyapa_pip_resume_scanning()`, `cyapa_pip_do_calibrate()`, `cyapa_pip_irq_cmd_handler()`, and `cyapa_pip_irq_handler()`.

## Control Flow

Initialization sets up completions, mutexes, PM stage tracking, and cached power state. State parsing examines PIP response length and report IDs, drains required descriptor/report payloads, and classifies the device as Gen5 application or bootloader. Operational check exits bootloader if needed, forces full active mode, enables proximity on platform versions that support it, reads system info, and validates the `CYTRA` product prefix.

PIP command flow is serialized by `pip->cmd_lock`. Before commands, the driver often drains stale output with `cyapa_empty_pip_output_data()` to release the interrupt line. Commands may wait by IRQ completion or polling. Response sort callbacks distinguish bootloader responses, application responses, HID descriptors, deep-sleep acknowledgements, and launch packets.

Firmware update flow validates TSG image headers and app-integrity metadata, initiates bootload with metadata and CRCs, writes each flash row except the final app-integrity row, and expects command-complete success responses. Baseline flow suspends scanning, retrieves global/local mutual and self IDAC data, executes panel scan, retrieves raw/diff/baseline data, then resumes scanning. IRQ flow first handles pending command responses, otherwise reads a PIP report and dispatches touch, button, proximity, or wakeup-event handling.

## Dependencies

The file depends on I2C master transfers, Linux input MT APIs, completions, mutexes, runtime PM, CRC-ITU-T, unaligned endian helpers, delays, and common CYAPA declarations from `cyapa.h`. It shares several PIP helpers and global command byte arrays with `cyapa_gen6.c`.

## Integration Points

`cyapa_gen5_ops` connects this implementation to the common CYAPA core. Several non-static `cyapa_pip_*` helpers are intentionally reused by Gen6 operations. Runtime PM integration appears in wakeup-event handling through `pm_runtime_get_sync()` and autosuspend release. Sysfs-facing calibration and baseline hooks are provided through the ops table.

## Risks

The most fragile area is PIP command/IRQ coordination: output queue draining, completion reference counts, response sorting, and stale touch reports must remain consistent or command responses may be lost. Firmware update relies on precise CRCs, row layout, metadata offsets, and Gen5/Gen6 image discrimination. Baseline retrieval infers electrode alignment and can return wrong diagnostics if system-info dimensions are wrong. Power management caches device power/sleep state and disables reports during suspend; stale cache values or ignored command failures can lead to missed wake events.

## Test and Build Signals

Build signals include successful compilation of shared PIP helpers used by both Gen5 and Gen6. Runtime signals include reliable state detection from app and bootloader modes, command responses received under active touch load, firmware-update completion with valid CRC/status, proximity enable handling, successful suspend/resume wake reports, and valid sysfs baseline output after scanning is suspended and resumed. Input testing should verify touch slots, button reports, proximity distance, and wakeup-event behavior.

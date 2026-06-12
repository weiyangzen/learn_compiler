# Research: sources/linux/drivers/input/mouse/cyapa_gen6.c

## Purpose

This file adds Cypress Gen6 support on top of the shared PIP protocol helpers implemented in the Gen5 file. It identifies Gen5 versus Gen6 devices through PIP fixed information, implements Gen6 system-info parsing, Gen6 power-mode and interrupt-control commands, Gen6 baseline diagnostics, and Gen6 operational checks. It exports `cyapa_gen6_ops`.

## Important APIs and Data Structures

Local protocol structures include `struct pip_app_cmd_head`, `struct pip_app_resp_head`, and `struct pip_fixed_info`. Gen6-specific command constants cover command/device IRQ enable/disable, active/low-power/button-only modes, interval get/set commands, and retrieve-data IDs for RX attenuator/IDAC and attenuator trim data.

Important functions include `cyapa_pip_state_parse()`, `cyapa_get_pip_fixed_info()`, `cyapa_gen6_read_sys_info()`, `cyapa_gen6_bl_read_app_info()`, `cyapa_gen6_config_dev_irq()`, `cyapa_gen6_set_proximity()`, `cyapa_gen6_change_power_state()`, `cyapa_gen6_set_interval_setting()`, `cyapa_gen6_get_interval_setting()`, `cyapa_gen6_deep_sleep()`, `cyapa_gen6_set_power_mode()`, `cyapa_pip_retrieve_data_structure()`, `cyapa_gen6_show_baseline()`, and `cyapa_gen6_operational_check()`.

## Control Flow

State parsing first tries to wake the device from deep sleep, drains pending PIP output, reads the HID descriptor, determines whether the device is in bootloader or application mode, then reads fixed information. Family ID `0x9B` with silicon high byte `0x0B` identifies Gen6; family ID `0x91` with silicon high byte `0x02` identifies Gen5. This parser therefore serves both Gen5/Gen6 discrimination and Gen6 state setup.

Operational checking rejects non-Gen6 devices, exits bootloader if needed, forces full-active mode, enables proximity, reads Gen6 system info, and validates that the product ID begins with `CYTRA`. System info populates platform/firmware version, electrode counts, physical size, absolute ranges, origin inversion flags, button capability, product ID, and aligned RX electrode count.

Power management uses Gen6 command IRQ suppression around mode transitions. OFF maps to PIP deep sleep. Full active maps to `GEN6_POWER_MODE_ACTIVE` and refreshes interval settings. Button-only maps directly to `GEN6_POWER_MODE_BTN_ONLY`. Other sleep intervals are assigned to one of two Gen6 low-power interval slots and then selected as LP mode 1 or 2.

Baseline diagnostics suspend scanning, retrieve RX attenuator/IDAC data, retrieve attenuator trim data, formats those values into the sysfs buffer, then resumes scanning.

## Dependencies

This file depends heavily on shared PIP helpers and constants from the Gen5 implementation and `cyapa.h`: command execution, response sorting, firmware update, deep sleep, proximity, scanning suspend/resume, calibration, IRQ handling, and empty-output draining. It also uses Linux I2C, input, mutex/completion headers, CRC helpers, delays, and unaligned endian access.

## Integration Points

`cyapa_gen6_ops` plugs into the common CYAPA core while reusing shared PIP firmware and IRQ callbacks. The state parser can classify both Gen5 and Gen6 PIP devices, making it an integration point between generation selection and operational ops. Gen6-specific power management integrates with system suspend paths through the common `.set_power_mode` callback and with sysfs baseline through `.show_baseline`.

## Risks

The file assumes specific Gen6 system-info byte offsets; wrong firmware layouts would corrupt dimensions or capabilities. Interrupt command suppression must be balanced so command responses do not interfere with suspend while device interrupts are restored afterward. The low-power interval cache mutates one of two hardware interval slots, so stale values can choose an unexpected LP mode. `cyapa_gen6_deep_sleep()` intentionally sends a ping that may receive only NAK; callers must tolerate that pattern. Baseline retrieval has fixed response buffer sizing tied to `GEN6_MAX_RX_NUM`.

## Test and Build Signals

Build signals include successful linking against shared `cyapa_pip_*` helpers. Runtime signals include correct Gen6 identification from app and bootloader modes, successful full-active transition during probe/resume, restored command IRQs after power transitions, valid system-info dimensions, working proximity enable, and baseline sysfs output that resumes scanning on success and failure. Suspend/resume tests should verify no stuck interrupt-disable state.

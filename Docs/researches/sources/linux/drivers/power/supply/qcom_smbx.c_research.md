# Research: sources/linux/drivers/power/supply/qcom_smbx.c

## Purpose

This file implements a Qualcomm SMB2-style switch-mode charger driver for PMICs such as PMI8998 and PM660. It exposes a USB charger power supply, initializes charger policy registers, reports charger type through APSD, reads USB input voltage/current via IIO channels, handles charger-related interrupts, and chooses conservative USB input current limits based on detected charger type.

## Important APIs/Data Structures

- `struct smb_chip` stores the parent regmap, PMIC base address, battery info, delayed status work, cable IRQ/wakeup state, IIO channels for USB input current and voltage, and the registered charger `power_supply`.
- `enum charger_status` maps charger status field values to logical charging states.
- `struct smb_init_register` and `smb_init_seq[]` define the vendor-derived register initialization sequence.
- `smb_psy_desc` describes the USB power supply and supports manufacturer/model, current, voltage, status, health, online, and USB type properties.
- `smb_status_change_work()` is the delayed APSD polling path that selects input current for SDP/CDP/DCP.

## Control Flow

`smb_probe()` allocates the chip state, gets the parent regmap and `reg` base address, obtains `usbin_v` and `usbin_i` IIO channels, runs `smb_init_hw()`, registers the charger power supply with a model-specific name, obtains battery info, initializes delayed work, programs float voltage from `voltage_max_design_uv`, requests named IRQs, sets the USB plugin IRQ as a wake IRQ, and schedules an initial status update.

`smb_init_hw()` walks `smb_init_seq[]` and updates each register field. The sequence configures Type-C defaults, VBUS/OTG control, recharge policy, charging enable, watchdog disablement, AICL behavior, precharge current, and a conservative 1 A fast-charge current cap.

Property reads call targeted helpers. `ONLINE` reads power path status, `USB_TYPE` waits for APSD completion, `STATUS` reads two charger status registers, `HEALTH` decodes error/temperature bits, and current/voltage-now use IIO only when the charger reports charging. `CURRENT_MAX` reads the ICL status; writing `CURRENT_MAX` writes `USBIN_CURRENT_LIMIT_CFG`.

IRQ handling is simple and event-driven. Battery overvoltage reports an error and notifies userspace, USB plugin schedules APSD work after 1.5 seconds, ICL changes notify userspace, and watchdog bark pets the watchdog register after notifying.

## Dependencies

- Parent Qualcomm PMIC regmap and platform `reg` address.
- Device tree compatibles `qcom,pmi8998-charger` and `qcom,pm660-charger`.
- IIO channels named `usbin_v` and `usbin_i`.
- Named platform IRQs `bat-ov`, `usb-plugin`, `usbin-icl-change`, and `wdog-bark`.
- Power-supply battery info, especially `voltage_max_design_uv`.
- PM wake IRQ support for USB plugin wakeup.

## Integration Points

- Registers one USB `power_supply`; the descriptor name is dynamically built from OF match data, for example `pmi8998-charger`.
- APSD result registers integrate charger-type detection with the power-supply `USB_TYPE` property.
- The IIO channel interface integrates PMIC ADC readings into `CURRENT_NOW` and `VOLTAGE_NOW`.
- Wake IRQ integration allows cable insertion/removal to wake the system.
- Battery information supplied through power-supply core drives float-voltage programming.

## Risks

- `smb_get_prop_health()` switches on the full status register value rather than masking individual bits, so combinations of health bits can fall through to `GOOD`.
- APSD may return `-EAGAIN`; the delayed work retries only three short times, then reruns APSD and reschedules after one second.
- `POWER_SUPPLY_PROP_STATUS` writes use `!val->intval` directly for suspend bit programming, so callers must pass expected status semantics.
- The driver requires both IIO channels and battery info at probe; missing firmware links defer or fail the whole charger.
- The initialization sequence contains board-safety assumptions, especially the 1 A fast-charge cap, which may surprise boards expecting higher configured charge current.

## Test/Build Signals

- Build should validate dependencies on `devm-helpers`, IIO consumer APIs, power-supply battery info, wake IRQ helpers, and regmap.
- Probe logs identify missing regmap, missing base address, missing IIO channels, failed hardware init, failed power-supply registration, missing battery info, and IRQ setup failures.
- Runtime tests should cover APSD transitions for SDP/CDP/DCP, `CURRENT_MAX` writes up to the 4.8 A guard, IIO readings while charging versus not charging, watchdog-bark handling, and wake from USB plugin IRQ.

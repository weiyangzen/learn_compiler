# Research: sources/linux/drivers/power/supply/88pm860x_charger.c

## Purpose

This file implements the Marvell 88PM860x USB charger power-supply driver. It controls PM8607 charger registers and PM8606 preregulator/thermal flags, exposes a `usb` power supply, and runs a small charging FSM driven by charger, battery, temperature, voltage, and fault IRQs.

## Important APIs/Data Structures

- `struct pm860x_charger_info` stores PMIC clients, registered USB power supply, IRQ list, FSM state, online/present/allowed flags, and a mutex.
- The FSM states are `FSM_INIT`, `FSM_DISCHARGE`, `FSM_PRECHARGE`, and `FSM_FASTCHARGE`.
- Hardware helpers include `measure_vchg()`, `set_vchg_threshold()`, `set_vbatt_threshold()`, `start_precharge()`, `start_fastcharge()`, `stop_charge()`, and `power_off_notification()`.
- `set_charging_fsm()` is the central decision point. It queries the `battery-monitor` power supply for battery voltage and presence, updates local state, and transitions between discharge, precharge, fast charge, or power-off notification.
- The power-supply descriptor exposes `STATUS` and `ONLINE` for the `usb` supply.

## Control Flow

Probe collects platform IRQ resources into a local array, selects PM8607 and companion PM8606 I2C clients, sets a default VCHG threshold, initializes the mutex, registers the USB power supply with `battery-monitor` as a supplicant, initializes charger state from `STATUS_2`, runs the FSM once, and requests threaded IRQs for charger detect, charge done, timeout, fault, temperature, VBAT, and VCHG.

The charger-detect handler updates `online` and `allowed` from `STATUS2_CHG`, runs the FSM, and notifies the USB supply. Temperature events query `battery-monitor` temperature and disable charging outside -10..40 C. Exception IRQs clear `allowed`. Charge-done IRQs handle precharge completion or, after a short delay, verify real full-charge by reading battery voltage and charger status before setting `POWER_SUPPLY_PROP_CHARGE_FULL` on the battery. VBAT and VCHG handlers reset thresholds, recover from PM8606 over-temperature, and manage over-voltage protection.

## Dependencies

The driver depends on `MFD_88PM860X` and `BATTERY_88PM860X` in Kconfig. It uses the PM860x MFD register APIs, the power-supply core, PM8607/PM8606 register definitions, platform IRQ resources, and a registered battery power supply named `battery-monitor`.

## Integration Points

The driver registers a `POWER_SUPPLY_TYPE_USB` supply named `usb` and declares `battery-monitor` as its supplied device. It reads battery voltage, presence, and temperature through the power-supply API and writes `POWER_SUPPLY_PROP_CHARGE_FULL` to synchronize the battery driver's coulomb-counter state after a confirmed full charge. It also relies on the PM8606 companion I2C address for preregulator setup and over-temperature recovery.

## Risks

`pm860x_charger_probe()` records the actual number of valid IRQs in `irq_nums` but later iterates over `ARRAY_SIZE(info->irq)`, so invalid or uninitialized IRQ entries can be requested if fewer than seven resources were present. Several register-programming helper calls in threshold and stop paths ignore return values. The FSM assumes `battery-monitor` is already registered and returns `-EINVAL` if lookup fails. Charger and battery interactions happen through global power-supply names, so renaming or multiple instances would break integration.

## Test/Build Signals

Kconfig builds this as `CHARGER_88PM860X`, dependent on `MFD_88PM860X && BATTERY_88PM860X`, and the Makefile maps it to `88pm860x_charger.o`. Runtime validation should show a registered `usb` power supply, successful PM8606 companion detection, all named IRQ handlers installed, FSM transitions logged by debug output, and correct battery `CHARGE_FULL` updates after charge completion.

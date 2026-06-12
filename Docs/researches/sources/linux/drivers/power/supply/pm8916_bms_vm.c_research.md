# Research: sources/linux/drivers/power/supply/pm8916_bms_vm.c

## Purpose
This file implements the Qualcomm PM8916 VM-BMS voltage-monitor battery driver. It exposes a battery power_supply backed by PMIC voltage measurements, reports current battery voltage, recently captured open-circuit voltage, simple health, and charge/discharge status inferred from suppliers.

## Important APIs/Data Structures
`struct pm8916_bms_vm_battery` stores the device, battery power_supply, battery-info pointer, parent regmap, peripheral base address, last OCV value/time, and current VBAT. `pm8916_bms_vm_battery_psy_desc` defines the `pm8916-bms-vm` battery with `STATUS`, `VOLTAGE_NOW`, `VOLTAGE_OCV`, and `HEALTH`.

Important hardware definitions include the PM8916 peripheral type check, VM-BMS enable/control registers, FIFO length/sample interval registers, OCV data register, FIFO data register, and secure-access/mode-control registers used for suspend/resume workarounds.

## Control Flow
Probe obtains the parent regmap, reads the `reg` base address, verifies the peripheral type, programs S1/S2 sample intervals, sets the FIFO length to two samples, enables VM-BMS, reads boot OCV, registers the battery power_supply, loads monitored battery info, requests the `fifo` IRQ, and stores driver data.

Property reads return charging status via `power_supply_am_i_supplied()`, health by comparing `vbat_now` against design min/max voltage from battery info, current voltage from `vbat_now`, and OCV only if the last captured OCV is less than 180 seconds old.

The FIFO IRQ bulk-reads voltage samples, uses the last sample as current VBAT after hardware scaling, and notifies the power_supply. Suspend unlocks secure registers and forces S3 OCV/sleep mode. Resume reads OCV, timestamps it, unlocks secure registers again, and returns the hardware to normal mode.

## Dependencies
The driver depends on the PM8916 parent regmap, platform IRQ named `fifo`, device-tree `reg`, power_supply, monitored battery information, timekeeping, and suspend/resume platform driver hooks.

## Integration Points
It integrates with charger/supplier drivers through `power_supply_am_i_supplied()` for status. Battery design limits come from the common power_supply battery-info parser. Userspace consumes the battery through the standard power_supply sysfs interface, while PM suspend/resume controls the VM-BMS measurement FSM.

## Risks
The FIFO bulk read uses raw `u16` storage and assumes regmap byte ordering/layout matches the hardware data stream. OCV is intentionally time-limited because the hardware only measures it reliably off or suspended; users must handle `-ENODATA`. Health depends on valid battery-info voltage limits; probe fails if battery info is absent. Suspend/resume mode writes use secure access and are hardware-quirk sensitive.

## Test/Build Signals
Build with PM8916 SPMI/regmap and power_supply support. Runtime signals include peripheral type validation, successful power_supply registration, FIFO IRQ updates changing `VOLTAGE_NOW`, `VOLTAGE_OCV` becoming unavailable after the timeout, status reflecting supplier online state, and suspend/resume logs staying clear of secure-mode write failures.

# Research: sources/linux/drivers/power/supply/88pm860x_battery.c

## Purpose

This file provides the Marvell 88PM860x battery-monitor power-supply driver. It measures battery presence, voltage, current, temperature, state of charge, and capacity for the PM8607 battery block, using PMIC register reads, GPADC measurements, coulomb-counter accumulation, and RTC-backed state-of-charge restoration.

## Important APIs/Data Structures

- `struct pm860x_battery_info` holds PMIC clients, registered battery power supply, IRQs, lock-protected presence/temperature state, capacity calibration, internal resistance, and persisted SOC tracking.
- `struct ccnt` stores accumulated positive/negative coulomb counts and converted total charge/discharge in mAh.
- `array_soc` maps open-circuit voltage in millivolts to percentage points.
- Measurement helpers include `measure_12bit_voltage()`, `measure_vbatt()`, `measure_current()`, `measure_temp()`, `calc_ocv()`, `calc_soc()`, `calc_capacity()`, and `calc_resistor()`.
- The power-supply descriptor registers `battery-monitor` with properties `PRESENT`, `CAPACITY`, `TECHNOLOGY`, `VOLTAGE_NOW`, `VOLTAGE_AVG`, `CURRENT_NOW`, and `TEMP`.

## Control Flow

Probe allocates driver state, obtains coulomb-counter and battery-present IRQs from platform resources, selects the PM8607 I2C client, initializes mutex and platform data, calls `pm860x_init_battery()`, applies platform capacity/resistance defaults, registers the `battery-monitor` power supply, and requests threaded IRQs.

Initialization enables GPADC and measurement blocks, enables IBAT/BAT_DET/CC, configures measurement sleep/off timing, enables GPADC1 battery detection, configures coulomb-counter averaging and GPADC bias, reads `STATUS_2` to set presence and TBAT/TINT temperature source, computes active OCV-based SOC, and restores prior SOC from RTC registers unless the battery wake-up log indicates removal.

Property reads perform live hardware conversions. Capacity combines coulomb-counter deltas from the startup SOC with OCV correction while discharging, clamps the result to 0..100, enforces monotonic decrease during discharge, and writes current capacity back into RTC registers. External power changes trigger `calc_resistor()`, which temporarily changes charger current to estimate battery internal resistance from voltage/current deltas.

## Dependencies

The driver depends on `MFD_88PM860X`, the PM860x register helper APIs, platform IRQ resources, the power-supply class, and optional `struct pm860x_power_pdata` values for maximum capacity and resistance. It also depends on PM8607 register definitions from `<linux/mfd/88pm860x.h>`.

## Integration Points

The exported power-supply name is `battery-monitor`, which the companion 88PM860x charger driver looks up by name and lists as its supplicant. The charger can set `POWER_SUPPLY_PROP_CHARGE_FULL` on this battery supply; that clears coulomb counts and resets startup SOC to 100. Battery presence and temperature updates notify the power-supply core through IRQ handlers and property reads rather than a separate polling worker.

## Risks

`ccnt_data` is file-static global state, so multiple PM860x battery instances would share coulomb-counter accumulation. `measure_vbatt()` in sleep mode builds a local `ret` value from LDO register bits but then computes from `*data`, which is not assigned in that path, making the sleep-mode conversion suspicious. Several initialization register writes are best-effort because `pm860x_init_battery()` returns void. Capacity depends on hard-coded OCV and NTC tables, default internal resistance, and temporary charger-current changes, all of which can be inaccurate for unsupported battery packs.

## Test/Build Signals

Kconfig exposes this through `BATTERY_88PM860X`, dependent on `MFD_88PM860X`, and the Makefile builds `88pm860x_battery.o` for that symbol. Build signals include successful compilation against PM860x MFD headers and power-supply APIs. Runtime signals include a registered `battery-monitor` supply, valid IRQ requests for coulomb and battery events, sane sysfs property reads, and capacity persistence across reboot through PM8607 RTC registers.

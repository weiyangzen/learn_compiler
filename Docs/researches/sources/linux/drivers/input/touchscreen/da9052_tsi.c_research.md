# Research: sources/linux/drivers/input/touchscreen/da9052_tsi.c

## Purpose

This file implements the DA9052 PMIC touchscreen interface driver. It configures PMIC GPIO/ADC/TSI registers, handles pen-down and data-ready IRQs, polls for pen release, and reports single-touch X/Y/pressure events.

## Important APIs/Data Structures

- `struct da9052_tsi` holds the parent `struct da9052`, input device, delayed pen work, and flags for stopped/ADC state.
- `da9052_ts_pendwn_irq()` switches from pen-down detection to TSI-ready sampling and schedules release polling.
- `da9052_ts_datardy_irq()` reads and reports current coordinates.
- `da9052_ts_pen_work()` polls the pen-down status bit and reports release when it clears.
- `da9052_configure_tsi()` programs GPIOs, ADC cadence, TSI mode, and LDO9 reference supply.

## Control Flow

Probe obtains the parent DA9052 object, allocates state and input, configures input IDs and ABS_X/ABS_Y/ABS_PRESSURE, disables pen detect and ADC, requests PMIC PENDOWN and TSIREADY IRQs, masks both, configures TSI hardware, registers input, and stores platform data. Opening clears `stopped`, unmasks PENDOWN, and enables the pen-detect circuit. On PENDOWN, the handler masks PENDOWN, unmasks TSIREADY, enables ADC, and schedules polling. TSIREADY reads X/Y/Z MSB plus LSB bits and reports BTN_TOUCH down with pressure. The delayed work keeps polling the LSB pen-status bit; when pen is up it disables ADC, reports release, clears pending event bits, masks TSIREADY, and unmasks PENDOWN. Close stops work, disables IRQs, balances interrupt enables if ADC was active, and disables pen detect.

## Dependencies

- DA9052 MFD register and IRQ APIs.
- Platform device `da9052-tsi`.
- Input core single-touch ABS/key reporting.
- Delayed work for release polling.

## Integration Points

- This driver depends on the DA9052 core for register access and logical IRQ mapping.
- Input consumers receive 10-bit X/Y/pressure coordinates.
- Remove restores LDO9 to `0x19`, frees PMIC IRQs, unregisters input, and frees state.

## Risks

- The driver manually manages IRQ enable/disable balance, including a special close path when ADC was active.
- Polling treats read errors like pen still down, which can extend active sampling indefinitely until a good read.
- Some error paths use non-devm allocations and explicit cleanup, so probe unwind correctness matters.
- There is no system PM handler in this file; lifecycle is tied mainly to input open/close and platform remove.

## Test/Build Signals

- Build signal: `module_platform_driver(da9052_tsi_driver)` registers the platform child.
- Probe signal: both DA9052 IRQ requests and TSI configuration must succeed before input registration.
- Runtime signal: PENDOWN should enable ADC and TSIREADY should report ABS_X/ABS_Y/ABS_PRESSURE.
- Release signal: polling should eventually emit BTN_TOUCH up and pressure zero.

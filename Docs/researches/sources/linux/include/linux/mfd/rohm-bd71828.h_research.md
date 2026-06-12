# Research: sources/linux/include/linux/mfd/rohm-bd71828.h

## Purpose
`rohm-bd71828.h` defines the shared hardware contract for the ROHM BD71828 PMIC. It names regulator IDs, voltage selector counts, mode/control masks, register offsets for regulator, GPIO, RTC, charger, battery, fuel-gauge, LED, interrupt, and IO-status blocks, and all main and sub-interrupt IDs/masks used by MFD and child drivers.

## Important APIs/Data Structures
The regulator enum covers seven buck regulators, LDO1-LDO6, SNVS LDO, and the regulator count. Voltage constants and masks define selector ranges for bucks and LDOs, including fixed 1.8 V LDO6. Register macros define power-state control, run-level/DVS behavior, regulator enable/control/mode/voltage registers, GPIO control and IO status, OUT32K, RTC and alarm blocks, charger and DCIN status/configuration, battery and temperature status, ADC/fuel-gauge/coulomb-counter registers, LED control, interrupt mask/status registers, and `BD71828_MAX_REGISTER`.

Main interrupt enum entries map top-level interrupt categories such as BUCK, DCIN, VSYS, charger, battery, battery monitor, temperature, and RTC, with matching top-level mask macros. The detailed interrupt enum names individual sub-events for buck OCP/PGFAULT, DCIN, pushbutton/watchdog/reset, VSYS, charger transitions, battery attach/temperature/faults, monitor thresholds, coulomb-counter events, over-current, temperature, and RTC alarms. Additional masks define individual status bits and output type configuration.

## Control Flow
The MFD core configures regmap and interrupt handling using the register and IRQ definitions. Child regulator code uses ID order, voltage counts, enable masks, DVS/run-level masks, and per-regulator voltage registers to register and control rails. RTC code uses the RTC start/alarm register constants. Charger and battery/fuel-gauge code reads DCIN, charge state, battery status, ADC, current, voltage, coulomb-counter, and threshold registers. GPIO, LED, and clock users consume their control registers and masks.

## Dependencies
The header includes `<linux/bits.h>`, `<linux/mfd/rohm-generic.h>`, and `<linux/mfd/rohm-shared.h>`. It is designed to integrate with ROHM generic/shared MFD helpers and Linux bit macros rather than declaring a standalone device structure.

## Integration Points
Regulator integration depends on the regulator enum order, selector counts, mode masks, DVS control bits, and register layout. Interrupt integration depends on top-level category masks, interrupt mask/status register addresses, and detailed sub-IRQ enum order. Power-supply integration uses charger, DCIN, battery, ADC, and coulomb-counter definitions. RTC integration uses `BD71828_REG_RTC_START`, alarm ranges, and RTC interrupt masks. GPIO/LED/OUT32K integration uses dedicated control and output-type macros.

## Risks
Top-level interrupt categories and detailed sub-events are separate namespaces; mixing their IDs or masks can produce wrong IRQ routing. The PMIC has many similarly named battery and charger registers, including multi-byte values with high/low parts and masked upper nibbles, so read/convert logic must be precise. DVS/run-level masks control voltage-selection policy; incorrect writes can move regulators from I2C-controlled to run-level-controlled behavior unexpectedly.

Because this header has no parent structure, consistency depends on external ROHM shared code selecting the right regmap and IRQ tables. Register constants must remain aligned with the PMIC datasheet and with descriptor arrays in child drivers.

## Test/Build Signals
Build signals include successful compilation of BD71828 MFD, ROHM shared helpers, regulator, RTC, power-supply/fuel-gauge, GPIO, LED, clock, and IRQ users. Runtime signals include correct regmap max-register handling, regulator registration for all BD71828 IDs, working run/idle/suspend/LPSR enable modes, RTC alarm interrupts, charger/DCIN/battery status reporting, fuel-gauge measurements, LED toggling, GPIO output configuration, and top-level plus sub-IRQ events matching hardware status bits.

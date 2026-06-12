# Research: sources/linux/drivers/power/supply/collie_battery.c

## Purpose
This file implements battery and charging support for the Sharp SL-5x00 Collie platform using the UCB1x00 companion chip. It exposes main and backup batteries through the power-supply class, reads voltage and temperature through UCB ADC channels gated by GPIOs, and controls the main charge-enable GPIO based on external power and full-detect state.

## Important APIs/Data Structures
`struct collie_bat` describes one battery: cached status, power-supply pointer, full-charge voltage, work mutex, optional presence callback, GPIOs for full and charge control, technology, ADC gate GPIOs, ADC channel numbers, dividers, and design voltage limits. Static instances `collie_bat_main` and `collie_bat_bu` define main and backup battery properties.

Important functions include `collie_read_bat()`, `collie_read_temp()`, `collie_bat_get_property()`, `collie_bat_update()`, `collie_bat_work()`, GPIO IRQ handler, PM suspend/resume, `collie_bat_probe()`, and `collie_bat_remove()`. Driver registration uses `ucb1x00_register_driver()` and `ucb1x00_unregister_driver()`.

## Control Flow
Probe first rejects non-Collie machines, stores the UCB pointer, obtains machine GPIOs for main full, main low, and charge-enable, requests UCB-owned GPIO descriptors for main battery ADC enable, main temperature ADC enable, and backup battery ADC enable, initializes work, registers main and backup battery power supplies, requests an IRQ on the main full GPIO, enables wakeup capability, and schedules an initial update.

ADC reads lock a global GPIO mutex, enable the relevant GPIO, wait for settling, enable the UCB ADC, read the configured channel synchronously, disable the ADC and GPIO, then scale the result by the configured divider. Updates run from workqueue context after external-power changes or full GPIO IRQs. The main battery charge GPIO is enabled while supplied and not full, disabled when full or discharging, and `power_supply_changed()` is emitted on status transitions. Suspend flushes pending work and optionally enables full-GPIO wake while charging; resume disables that wake and schedules an update.

## Dependencies
The driver depends on the UCB1x00 MFD/ADC/GPIO framework, gpiolib descriptors and GPIO chip APIs, power-supply core, Sharp Collie machine headers, machine detection, interrupts, workqueues, mutexes, and optional PM support.

## Integration Points
The driver binds as a UCB1x00 child driver rather than a platform or I2C driver. It integrates with board-provided GPIO lookup names for main battery full, low, and charge control, and directly requests UCB GPIO numbers for ADC gating. The registered power supplies are `main-battery` and `backup-battery`; the main battery sets `use_for_apm`.

## Risks
The driver uses static global battery objects and a global UCB pointer, so it is effectively single-device and machine-specific. Backup battery status is not actively updated by `collie_bat_work()`, which only updates the main battery. GPIO and power-supply registration use manual cleanup paths, so error ordering must stay correct. ADC conversions require GPIO settle delays and global serialization. Full-charge voltage is sampled at the transition to full and reused as `VOLTAGE_MAX`, so noisy ADC or IRQ timing affects reported maximum voltage. The obtained main-low GPIO is not otherwise used.

## Test/Build Signals
Build signals include successful compilation for the Collie architecture with UCB1x00, GPIO, IRQ, and power-supply enabled. Runtime signals are probe only on `machine_is_collie()`, both power supplies registering, ADC reads returning scaled values, charger GPIO toggling with external supply and full GPIO state, IRQs on full-detect transitions scheduling work, wakeup enable during charging suspend, and remove unregistering supplies, freeing GPIOs, freeing IRQ, and canceling work.

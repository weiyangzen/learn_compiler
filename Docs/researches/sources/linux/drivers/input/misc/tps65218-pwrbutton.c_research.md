# Research: sources/linux/drivers/input/misc/tps65218-pwrbutton.c

## Purpose
Power-button driver for TI TPS65217 and TPS65218 PMICs. It reads the PMIC status register on IRQ and reports `KEY_POWER`.

## Important APIs/Data Structures
`struct tps6521x_data` abstracts chip-specific status register, button mask, and input name. `struct tps6521x_pwrbutton` stores device, regmap, input device, chip data, and physical path.

## Control Flow
Probe matches OF data, allocates private/input structures, initializes input identity, obtains the parent regmap, enables wakeup, requests IRQ 0 for both rising/falling edges, and registers input. The IRQ reads chip-specific status, reports key down when the mask is set, triggers `pm_wakeup_event()` on press, reports release otherwise, and syncs.

## Dependencies
Depends on TPS65217/TPS65218 MFD headers, parent regmap, OF compatibles `ti,tps65217-pwrbutton` and `ti,tps65218-pwrbutton`, platform ID table, and input core.

## Integration Points
Runs as a PMIC child and uses the PMIC's interrupt/status register. It exposes wake-capable power input.

## Risks
No explicit check that `dev_get_regmap()` succeeded before IRQ use. `platform_get_irq()` errors are collapsed to `-EINVAL`. OF match is required even though a platform ID table exists.

## Test/Build Signals
Build requires TI MFD symbols. Runtime validation is correct OF data selection, status register read, press/release polarity per chip, and wakeup behavior.

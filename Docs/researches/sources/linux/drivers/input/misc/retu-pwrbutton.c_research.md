# Research: sources/linux/drivers/input/misc/retu-pwrbutton.c

## Purpose
Power-button driver for Nokia Retu PMIC devices. It reports the Retu PWRONX status bit as Linux `KEY_POWER`.

## Important APIs/Data Structures
The driver uses the parent `struct retu_dev`, `retu_read(RETU_REG_STATUS)`, and bit `RETU_STATUS_PWRONX`. The input device stores the Retu pointer with `input_set_drvdata()`.

## Control Flow
Probe obtains IRQ 0, allocates an input device, enables `KEY_POWER`, stores the parent Retu device, requests a threaded IRQ, and registers input. The IRQ handler reads the status register, inverts `PWRONX` to derive pressed state, reports `KEY_POWER`, and syncs.

## Dependencies
Depends on the Retu MFD driver, platform IRQ resource, input core, and threaded IRQ support.

## Integration Points
Runs as a Retu MFD child. It exports power-button state only; power-management policy remains outside this file.

## Risks
`retu_read()` errors are not explicitly handled in the IRQ handler, so an invalid read may produce misleading state. Press polarity depends on `PWRONX` being active low.

## Test/Build Signals
Build requires `linux/mfd/retu.h`. Runtime validation is IRQ delivery, Retu status-bit changes on button action, and correct evdev down/up transitions.

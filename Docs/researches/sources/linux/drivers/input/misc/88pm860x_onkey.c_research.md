# Research: sources/linux/drivers/input/misc/88pm860x_onkey.c

## Purpose

This file implements the Marvell 88PM860x PMIC ONKEY driver. It reports ONKEY status as `KEY_POWER` and keeps long-press wakeup detection enabled.

## Important APIs/Data Structures

- `struct pm860x_onkey_info` stores input device, parent chip, selected I2C client, device pointer, and IRQ.
- `pm860x_onkey_handler()` reads status, reports key state, and enables long-onkey detection.
- `pm860x_onkey_probe()` allocates devm-managed state/input, registers input, requests the threaded IRQ, and enables wakeup.
- `pm860x_onkey_suspend()` and `pm860x_onkey_resume()` set or clear the parent chip wakeup flag.

## Control Flow

Probe obtains the platform IRQ, allocates state, selects the main or companion I2C client depending on chip ID, allocates input, sets `KEY_POWER`, registers input, requests a threaded IRQ, stores driver data, and initializes device wakeup. The IRQ handler reads `PM8607_STATUS_2`, masks `ONKEY_STATUS`, reports the power key state, syncs, and writes `PM8607_WAKEUP` bits to enable eight-second long-onkey detection. Suspend and resume modify `chip->wakeup_flag` when device wakeup is enabled.

## Dependencies

The driver depends on the 88PM860x MFD helpers, I2C, platform IRQs, devm input allocation, threaded IRQs, and input core.

## Integration Points

It binds as platform driver `88pm860x-onkey`, selected by `CONFIG_INPUT_88PM860X_ONKEY`, and exposes an input device named `88pm860x_on`.

## Risks

The status read return value is masked without checking for negative errors. Long-onkey enable writes in the IRQ handler are not checked. Wakeup behavior relies on a shared parent-chip flag rather than local IRQ wake calls.

## Test/Build Signals

Signals include successful selection of the correct I2C client, input registration, threaded IRQ delivery, PM8607 status reads, wakeup register writes, and wakeup flag transitions during suspend/resume.

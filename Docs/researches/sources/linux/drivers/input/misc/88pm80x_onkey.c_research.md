# Research: sources/linux/drivers/input/misc/88pm80x_onkey.c

## Purpose

This file implements the Marvell 88PM80x PMIC ONKEY input driver. It reports the PMIC ONKEY status as `KEY_POWER` and configures long-press detection timing.

## Important APIs/Data Structures

- `struct pm80x_onkey_info` stores the input device, parent PMIC chip, regmap, and IRQ.
- `pm80x_onkey_handler()` reads PM800 status and reports power-key state.
- `pm80x_onkey_probe()` allocates input state, requests the PMIC IRQ, registers input, and programs long-onkey configuration.
- `pm80x_onkey_remove()` frees the PMIC IRQ, unregisters input, and releases state.

## Control Flow

Probe gets the parent `pm80x_chip`, allocates state manually, obtains the platform IRQ, validates the parent regmap, allocates and configures an input device, requests the PMIC IRQ through `pm80x_request_irq()`, registers the input device, stores driver data, enables long ONKEY detection, sets an eight-second long-press interval, and enables wakeup. The IRQ handler reads `PM800_STATUS_1`, masks `PM800_ONKEY_STS1`, reports that value as `KEY_POWER`, and syncs input. Remove undoes IRQ and input allocation.

## Dependencies

The driver depends on the 88PM80x MFD core, regmap, platform child devices, input core, and PM hooks delegated to `pm80x_dev_suspend` and `pm80x_dev_resume`.

## Integration Points

It binds as platform driver `88pm80x-onkey` and is selected by `CONFIG_INPUT_88PM80X_ONKEY`. Userspace sees an I2C-bus input device named `88pm80x_on`.

## Risks

Manual allocation and cleanup require correct unwind paths. Register update failures for long-press configuration are not checked. The IRQ status value is passed directly as the key value after masking, relying on nonzero semantics.

## Test/Build Signals

Signals include parent regmap availability, PMIC IRQ request success, input registration, status reads on ONKEY interrupts, long-press register writes, and wakeup behavior across suspend.

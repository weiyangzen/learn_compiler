# Research: sources/linux/drivers/input/misc/88pm886-onkey.c

## Purpose

This file implements the Marvell 88PM886 PMIC ONKEY input driver. It exposes the PMIC onkey status as a Linux `KEY_POWER` input event.

## Important APIs/Data Structures

- `struct pm886_onkey` stores the input device and parent `pm886_chip`.
- `pm886_onkey_irq_handler()` reads the PMIC status register through regmap and reports `KEY_POWER`.
- `pm886_onkey_probe()` allocates state/input, gets the IRQ, requests a no-suspend threaded IRQ, and registers input.
- `pm886_onkey_id_table` provides platform matching.

## Control Flow

Probe gets parent chip data, allocates devm-managed state and input, obtains the platform IRQ, configures input name/physical path/bus type, sets `KEY_POWER` capability, requests a threaded IRQ with `IRQF_ONESHOT | IRQF_NO_SUSPEND`, and registers input. The IRQ handler reads `PM886_REG_STATUS1`, masks `PM886_ONKEY_STS1`, reports the power key state, and syncs input.

## Dependencies

The file depends on the 88PM886 MFD core, regmap, platform devices, IRQ threading, and Linux input core.

## Integration Points

It binds to platform ID `88pm886-onkey`, selected by `CONFIG_INPUT_88PM886_ONKEY`, and creates an input device named `88pm886-onkey`.

## Risks

There is no explicit wakeup initialization in this file despite use of `IRQF_NO_SUSPEND`. The status bit is reported as a nonzero key value rather than normalized boolean. Functionality depends entirely on the parent MFD regmap.

## Test/Build Signals

Signals include platform IRQ acquisition, regmap status reads on interrupts, input registration, no-suspend IRQ delivery, and correct press/release state transitions.

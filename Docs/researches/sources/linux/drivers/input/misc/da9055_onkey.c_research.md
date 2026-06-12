# Research: sources/linux/drivers/input/misc/da9055_onkey.c

## Purpose
`da9055_onkey.c` exposes the Dialog DA9055 PMIC ONKEY pin as a Linux `KEY_POWER` input device. Like related Dialog onkey drivers, it polls status with delayed work to synthesize release because the hardware interrupt only indicates assertion.

## Important APIs/Data Structures
`struct da9055_onkey` holds the parent `struct da9055`, input device, and delayed work. The driver uses `da9055_reg_read()` for `DA9055_REG_STATUS_A`, `request_threaded_irq()` for the named `ONKEY` interrupt, and input key reporting helpers.

## Control Flow
`da9055_onkey_probe()` gets the platform IRQ named `ONKEY`, allocates state and an input device, sets `KEY_POWER` capability, initializes delayed work, requests a high-triggered oneshot threaded IRQ, registers input, and saves drvdata. The IRQ handler immediately reports a press, syncs it, then calls `da9055_onkey_query()`.

`da9055_onkey_query()` reads `DA9055_REG_STATUS_A`, checks `DA9055_NOKEY_STS`, reports release when the status bit clears, and schedules another poll after 10 ms while the key remains asserted. Removal resolves/free the virq, cancels delayed work, and unregisters the input device.

## Dependencies
This driver depends on the DA9055 MFD core/register definitions, regmap IRQ infrastructure for virq mapping in remove, platform IRQ resources, input core, interrupts, and workqueues.

## Integration Points
It registers as platform driver `da9055-onkey` and exposes input device `da9055-onkey`. The MFD parent must provide DA9055 drvdata and an IRQ resource named `ONKEY`.

## Risks
The release path relies on polling and register-read success. Probe requests the IRQ before registering input, which creates a narrow ordering concern similar to other onkey drivers. Removal calls `platform_get_irq_byname()` then `regmap_irq_get_virq()`, so resource naming and MFD IRQ-domain setup must match exactly.

## Test/Build Signals
Build requires DA9055 MFD support and input/platform IRQ support. Runtime validation is an evdev trace showing one `KEY_POWER` press at interrupt time and a release after `DA9055_NOKEY_STS` clears, with no repeated register-read errors.

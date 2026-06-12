# Research: sources/linux/drivers/input/misc/da9052_onkey.c

## Purpose
`da9052_onkey.c` reports the DA9052 PMIC ONKEY pin as `KEY_POWER` through the Linux input subsystem. It compensates for hardware that only interrupts on assertion by polling status in delayed work until release is observed.

## Important APIs/Data Structures
`struct da9052_onkey` stores the parent `struct da9052`, the input device, and a `delayed_work` item. The driver uses DA9052 MFD helpers `da9052_reg_read()`, `da9052_request_irq()`, and `da9052_free_irq()`. Input events are emitted with `input_report_key()` and `input_sync()`.

## Control Flow
`da9052_onkey_probe()` retrieves the parent DA9052 MFD data, allocates state and input device, initializes delayed work, requests `DA9052_IRQ_NONKEY`, registers the input device, and stores driver data. `da9052_onkey_irq()` calls `da9052_onkey_query()`.

`da9052_onkey_query()` reads `DA9052_STATUS_A_REG`, interprets `DA9052_STATUSA_NONKEY` as not pressed, reports `KEY_POWER`, and reschedules delayed work after 50 ms while pressed. `da9052_onkey_remove()` frees the PMIC IRQ, cancels delayed work, unregisters input, and frees memory.

## Dependencies
The file depends on the DA9052 MFD core and register definitions, platform-device binding from the MFD cell, input core, and workqueues.

## Integration Points
It registers a platform driver named `da9052-onkey` with module alias `platform:da9052-onkey`. The parent device must provide DA9052 drvdata and the `DA9052_IRQ_NONKEY` interrupt through the MFD layer.

## Risks
Release is synthesized by polling, so delays or failed register reads can leave a stale pressed state until the next successful query. The probe uses a mix of manual allocation and manual cleanup, making the error paths important for leak avoidance. Input registration occurs after IRQ registration, so an early interrupt before registration would call into an allocated but not-yet-registered input device.

## Test/Build Signals
Build requires DA9052 MFD headers and input/platform support. Runtime signals include successful registration of `da9052-onkey`, no PMIC register-read errors, and evdev events showing `KEY_POWER` press and release after a physical ONKEY assertion.

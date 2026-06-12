# Research: sources/linux/drivers/input/keyboard/cypress-sf.c

## Purpose
This I2C driver supports Cypress StreetFighter touchkey devices such as `cypress,sf3155`. It powers the device with two regulators, registers a key input device, and reports button state changes from a status register on threaded IRQs.

## Important APIs/Data Structures
- `struct cypress_sf_data`: I2C client, input device, `vdd`/`avdd` regulators, dynamic keycode array, cached keystate bitmap, and key count.
- `CYPRESS_SF_REG_BUTTON_STATUS`: status register read by the IRQ handler.
- `cypress_sf_irq_handler()`: reads current key bits, XORs with cached state, reports only changed keys, syncs, and updates the cache.

## Control Flow
Probe allocates state, gets and enables regulators, reads `linux,keycodes` or defaults to two keys (`KEY_BACK`, `KEY_MENU`), allocates/registers the input device, and requests a threaded IRQ. A devres action disables regulators on teardown.

Suspend disables the IRQ and regulators. Resume re-enables regulators and then the IRQ.

## Dependencies
- I2C, input, regulator bulk APIs, interrupt handling, device property parsing, and PM ops.
- I2C ID `cypress-sf` and OF compatible `cypress,sf3155`.

## Integration Points
- Registers I2C driver `cypress-sf` and input device named `cypress-sf`.
- Uses firmware `linux,keycodes` to define the number and meaning of touch buttons.

## Risks
- If reading `linux,keycodes` fails after a non-default count was derived, only the first two defaults are assigned, leaving extra allocated entries zero.
- IRQ handler returns `IRQ_NONE` on I2C read failure, which can interact poorly with shared/level-triggered IRQ diagnostics.
- Suspend has no wakeup handling; powered-off touchkeys cannot wake the system through this path.

## Test/Build Signals
- Build requires I2C, input, regulator, IRQ, and PM support.
- Runtime validation should confirm both regulators are present/enabled, status register bits match configured keycodes, changed-state reporting works, and suspend/resume cycles restore IRQ delivery.

# Research: sources/linux/drivers/input/misc/rk805-pwrkey.c

## Purpose
Rockchip RK805 PMIC power-key driver. It maps separate falling and rising IRQs to `KEY_POWER` press and release events.

## Important APIs/Data Structures
No private struct is needed; the input device is passed as IRQ data. It uses `devm_request_any_context_irq()` for the two IRQs and `device_init_wakeup()` on the platform device.

## Control Flow
Probe allocates input, sets name/phys/bus, enables `KEY_POWER`, obtains IRQ 0 for falling and IRQ 1 for rising, requests each IRQ with matching trigger flags, registers input, stores driver data, and enables wakeup. Falling IRQ reports key down; rising IRQ reports key up.

## Dependencies
Depends on RK805 MFD/platform child providing two IRQ resources in the expected order and input core availability.

## Integration Points
The platform alias is `rk805-pwrkey`; the parent PMIC supplies interrupt routing. Wakeup capability is advertised through the device PM core.

## Risks
IRQ order must match probe assumptions. Wakeup is initialized but no explicit suspend/resume wake IRQ handling appears in this file, so behavior depends on parent IRQ wake support.

## Test/Build Signals
Build signal is platform-driver compilation. Runtime tests are press/release IRQ trigger polarity, evdev `KEY_POWER` transitions, and suspend wake behavior on RK805 systems.

# Research: sources/linux/drivers/input/misc/tps65219-pwrbutton.c

## Purpose
Power-button driver for TI TPS65219 PMIC. It reports push/release IRQs as `KEY_POWER` and configures PMIC pushbutton interrupt/pin mode.

## Important APIs/Data Structures
`struct tps65219_pwrbutton` stores device, input device, and physical path. The parent `struct tps65219` supplies the regmap used to unmask pushbutton interrupts and configure `PB/EN/VSENSE`.

## Control Flow
Probe allocates input, enables `KEY_POWER`, enables wakeup, obtains push and release IRQs, registers threaded handlers, registers input, clears the PMIC interrupt mask bit, and sets MFP2 to pushbutton mode. Push IRQ reports key down and calls `pm_wakeup_event()`; release IRQ reports key up. Remove masks the pushbutton interrupt again.

## Dependencies
Depends on TPS65219 MFD, parent regmap, two platform IRQ resources, platform ID table, and input core.

## Integration Points
The driver modifies PMIC register configuration, so it is not only an IRQ adapter. Userspace receives power-key events; system PM sees wakeup capability.

## Risks
Regmap writes after input registration are not checked in probe, so PMIC interrupt/pin configuration failures may go unnoticed. IRQ resource names passed to request use `dev->init_name`, which may be NULL on some devices.

## Test/Build Signals
Build requires TPS65219 headers. Runtime checks are push/release events, successful interrupt unmask and MFP configuration, remove-time masking, and suspend wake.

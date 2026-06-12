# Research: sources/linux/drivers/input/misc/tps6594-pwrbutton.c

## Purpose
Power-button driver for TI TPS6594 PMICs. It maps separate push and release interrupts to Linux `KEY_POWER`.

## Important APIs/Data Structures
`struct tps6594_pwrbutton` stores device, input device, and physical path. The driver uses platform IRQ resources and input key reporting; it includes TPS6594/regmap headers but does not read registers.

## Control Flow
Probe allocates private and input devices, sets input identity, enables `KEY_POWER`, enables wakeup, obtains IRQ 0 and IRQ 1, requests threaded push/release IRQ handlers using resource names, and registers input. Push reports key down and wakes the system; release reports key up.

## Dependencies
Depends on the TPS6594 MFD/platform device providing two IRQ resources and platform ID `tps6594-pwrbutton`.

## Integration Points
Exposes PMIC power-button events through evdev and PM wakeup. Interrupt routing and PMIC configuration are expected to be handled by the parent MFD.

## Risks
The handler names use `pdev->resource[0/1].name`, so missing resource names may affect diagnostics. IRQ errors are returned as `-EINVAL`, losing specific causes. No register status verification guards against missed edge interrupts.

## Test/Build Signals
Build requires input/platform support and TPS6594 headers. Runtime tests are push/release IRQ mapping, evdev state transitions, and wakeup from suspend.

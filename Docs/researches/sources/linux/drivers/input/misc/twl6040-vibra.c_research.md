# Research: sources/linux/drivers/input/misc/twl6040-vibra.c

## Purpose
TWL6040 dual-vibrator force-feedback driver. It controls left/right vibrator drivers with regulator supplies, PMIC power, overcurrent handling, and calibrated output codes.

## Important APIs/Data Structures
`struct vibra_info` stores input, work, IRQ, speed/direction, driver/motor resistances, two regulator supplies, and parent `struct twl6040`. `twl6040_vibra_code()` computes signed output code from supply voltage, resistance, magnitude, and direction.

## Control Flow
Probe finds the parent `vibra` OF child, reads resistance and optional voltage properties, requests the vibra IRQ, gets `vddvibl` and `vddvibr` regulators from the parent, optionally sets voltages, creates input, registers memless FF, and registers input. Play stores weak/strong magnitudes and direction then schedules work. Work refuses to run if routed for audio, enables regulators/PMIC/drivers when needed, applies computed left/right `VIBDAT` values, or disables when both speeds are zero. IRQ handler handles left/right overcurrent by warning and clearing enable bits. Suspend/close cancel work and disable active hardware.

## Dependencies
Depends on TWL6040 MFD APIs, regulator framework, OF properties for motor characteristics, platform IRQ, and input FF.

## Integration Points
Integrates with TWL6040 power state and audio/vibrator routing. It exposes one rumble device backed by two physical motors.

## Risks
Invalid zero resistance combinations fail probe, but unrealistic nonzero values can still miscalibrate output. Regulator enable failure leaves work without retry policy. Audio routing suppresses effects. Older chip errata path temporarily disables overcurrent protection.

## Test/Build Signals
Build requires TWL6040 and regulator support. Runtime checks are regulator voltage setup, overcurrent IRQ handling, weak/strong independent motor output, direction sign, audio-route refusal, and suspend/close shutdown.

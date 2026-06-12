# Research: sources/linux/drivers/input/misc/twl4030-vibra.c

## Purpose
TWL4030 vibrator force-feedback driver. It controls the PMIC audio/vibra H-bridge and maps rumble effects to PWM speed and direction.

## Important APIs/Data Structures
`struct vibra_info` stores device/input, work item, enabled state, speed, direction, and whether a codec child coexists. It uses TWL4030 audio resource helpers, TWL I2C register access, and memless `FF_RUMBLE`.

## Control Flow
Probe requires a parent OF node, detects codec coexistence, creates input, registers memless FF, registers input, disables LEDA/LEDB because they share PWM resources, and stores state. Play converts strong magnitude to speed, weak fallback to lower-resolution speed, derives direction from `effect->direction`, and schedules work. Work checks coexistence/audio selection, enables audio power/APLL and H-bridge if needed, programs direction and PWM, or disables hardware when speed is zero. Suspend disables active hardware; resume disables shared LEDs again.

## Dependencies
Depends on TWL4030 MFD/audio APIs, parent OF node, input FF, and workqueues.

## Integration Points
Shares TWL4030 audio/vibra resources and LED PWM resources. Device compatible is platform alias `twl4030-vibra`.

## Risks
TWL I2C read/write return values are mostly ignored. Coexistence with codec routing can silently suppress vibration. LED disabling is a cross-function side effect. Magnitude-to-PWM mapping is coarse and inverted at register write.

## Test/Build Signals
Build requires TWL4030 audio/MFD headers. Runtime checks are FF rumble start/stop, direction bit changes, no vibration while routed to audio, suspend shutdown, and LED resource interaction.

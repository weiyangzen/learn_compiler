# Research: sources/linux/drivers/input/misc/regulator-haptic.c

## Purpose
Force-feedback haptic driver that drives a vibration motor through a voltage regulator. Rumble magnitude maps to a voltage between configured minimum and maximum microvolts.

## Important APIs/Data Structures
`struct regulator_haptic` stores device/input/regulator pointers, work item, mutex, active/suspended flags, min/max voltages, and current magnitude. It uses exclusive regulator access and `input_ff_create_memless()` with `FF_RUMBLE`.

## Control Flow
Probe reads min/max voltage from platform data or OF properties, obtains exclusive `haptic` regulator, creates the input device, registers a memless rumble callback, and registers input. The play callback stores strong magnitude or weak fallback and schedules work. Work takes the mutex and, if not suspended, sets regulator voltage and enables/disables the regulator based on magnitude. Close cancels work and forces zero voltage. Suspend disables output and marks suspended; resume clears suspension and reapplies any remembered magnitude.

## Dependencies
Depends on regulator framework, platform data or OF properties `min-microvolt` and `max-microvolt`, input force-feedback, workqueues, and mutex helpers.

## Integration Points
Device tree compatible is `regulator-haptic`; platform data can provide equivalent voltage limits. Userspace interacts through FF rumble effects.

## Risks
Bad voltage limits can overdrive or underdrive hardware; the code does not validate `max_volt >= min_volt`. Work and close share regulator state, so callers depend on mutex and cancel ordering. Magnitude scaling is linear and may not match motor response.

## Test/Build Signals
Build needs regulator/input FF. Runtime tests should verify zero disables regulator, maximum reaches `max-microvolt`, intermediate magnitudes set expected voltages, close stops output, and suspend/resume preserves requested state safely.

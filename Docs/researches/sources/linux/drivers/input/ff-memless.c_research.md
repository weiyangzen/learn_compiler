# Research: sources/linux/drivers/input/ff-memless.c

## Purpose

`ff-memless.c` implements force-feedback support for devices that cannot store and schedule effects in hardware. It keeps generic software state for up to 16 effects, combines simultaneously active effects into hardware-playable commands, applies gain and envelopes, and drives a driver-provided `play_effect` callback.

## Important APIs/Data Structures

- `struct ml_device` stores private driver data, effect states, global gain, a timer, owning `input_dev`, and `play_effect`.
- `struct ml_effect_state` tracks the uploaded effect pointer, started/playing/aborting flags, repeat count, start/stop times, and last envelope adjustment time.
- `input_ff_create_memless()` is the exported setup API for drivers.
- `ml_ff_upload()`, `ml_ff_playback()`, `ml_ff_set_gain()`, and `ml_ff_destroy()` are installed into `struct ff_device`.
- `ml_combine_effects()` synthesizes combined `FF_CONSTANT`, `FF_RUMBLE`, or `FF_PERIODIC` output.

## Control Flow

A driver calls `input_ff_create_memless(dev, data, play_effect)`. The helper allocates `struct ml_device`, enables gain, calls `input_ff_create()` with `FF_MEMLESS_EFFECTS`, installs callbacks, optionally emulates periodic sine/triangle/square support on rumble devices, and binds each state entry to the generic `ff->effects` slot.

Playback events call `ml_ff_playback()` under `dev->event_lock`. Positive values start or restart an effect, set repeat count, compute `play_at` and `stop_at`, and then call `ml_play_effects()`. Zero values either mark a currently playing effect as aborting or clear a pending effect. `ml_play_effects()` repeatedly builds one combined effect per compatible output type using `ml_get_combo_effect()`, calls the driver callback, and schedules the timer for the next delay, stop, or envelope update.

## Dependencies

This file depends on `ff-core.c`, input force-feedback UAPI types, timers, jiffies, fixed-point trigonometry helpers, spinlocks, and module infrastructure. It assumes the low-level driver can translate the synthesized `struct ff_effect` into hardware commands.

## Integration Points

Low-level gamepad, joystick, and USB drivers use `input_ff_create_memless()` when hardware only exposes immediate motor commands. The input core routes `EV_FF` playback and `FF_GAIN` events into the callbacks installed here, while evdev handles userspace upload and erase requests.

## Risks

Effect mixing is approximate: constants are packed into ramp fields for x/y force, periodic effects may be represented as rumble, and direction is averaged by force. Timer scheduling depends on jiffies and envelope intervals, so long delays or missed timers can alter perceived playback. `ml_ff_upload()` restarts timing for already-started effects but does not validate hardware-specific constraints; the driver callback must tolerate synthesized effects. Teardown must delete the timer synchronously to avoid use-after-free.

## Test/Build Signals

Build signals include `CONFIG_INPUT_FF_MEMLESS` users resolving `input_ff_create_memless`. Runtime signals include successful effect upload on a memless device, motor updates after `EV_FF` playback writes, gain changes affecting active effects, repeated effects rescheduling through the timer, and no timer activity after device unregister.

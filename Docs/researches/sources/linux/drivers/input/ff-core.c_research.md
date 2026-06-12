# Research: sources/linux/drivers/input/ff-core.c

## Purpose

`ff-core.c` provides the generic force-feedback lifecycle for input devices. It allocates `struct ff_device`, validates uploaded effects, tracks effect ownership by file handle, dispatches playback/control events, erases effects, and frees force-feedback state during input-device teardown.

## Important APIs/Data Structures

- `struct ff_device` is attached to `input_dev->ff` and stores `effects`, `effect_owners`, `ffbit`, `max_effects`, `mutex`, driver callbacks, and private data.
- `input_ff_create()` allocates force-feedback state and installs `dev->flush = input_ff_flush` and `dev->event = input_ff_event`.
- `input_ff_upload()`, `input_ff_erase()`, `input_ff_flush()`, `input_ff_event()`, and `input_ff_destroy()` are exported GPL symbols.
- `check_effect_access()` enforces effect id bounds and per-file ownership.
- `compat_effect()` can convert rumble effects into periodic sine effects when the device supports periodic effects internally.

## Control Flow

Drivers set supported force-feedback bits in `dev->ffbit`, call `input_ff_create()`, and then fill callback hooks such as `upload`, `erase`, `playback`, `set_gain`, `set_autocenter`, and `destroy`. Userspace uploads arrive through evdev and call `input_ff_upload()`. The function validates effect type, waveform, and emulation compatibility, selects a free id or verifies access to an existing id, calls the driver upload hook, and commits the new effect and owner under `dev->event_lock`.

Erase requests lock `ff->mutex`, verify ownership, stop playback by calling `playback(dev, effect_id, 0)`, clear the owner, and optionally call the driver erase hook. Flush iterates all slots and erases effects matching the file owner, or all effects when the file is `NULL`. Playback is driven by `input_ff_event()`, which handles `FF_GAIN`, `FF_AUTOCENTER`, or effect-id events.

## Dependencies

The file depends on the Linux input UAPI force-feedback structs, input-device capability bitmaps, mutexes, spinlocks, overflow-safe allocation helpers, and driver-supplied force-feedback callbacks. It is reached primarily from evdev ioctls and from injected `EV_FF` events.

## Integration Points

Input drivers integrate by advertising `EV_FF` capabilities and installing callbacks after `input_ff_create()`. Evdev integrates via `EVIOCSFF`, `EVIOCRMFF`, `EVIOCGEFFECTS`, and `write()`/`input_inject_event()` of `EV_FF` events. `input_dev_release()` calls `input_ff_destroy()` through the input core.

## Risks

Effect ownership is per file handle; skipping `check_effect_access()` would let one client erase or modify another client's effects. The upload path must preserve compatibility between old and new effect types. `input_ff_flush()` ignores individual erase errors, which is acceptable for cleanup but can hide driver failures. Driver callbacks are invoked while generic locks are held, so callback sleep/locking behavior must match expectations.

## Test/Build Signals

Build signals are provided by successful compilation of input force-feedback users and exported symbol resolution. Runtime signals include `EVIOCGEFFECTS` reporting the configured slot count, `EVIOCSFF` assigning ids, `EVIOCRMFF` enforcing ownership, `close()` flushing owned effects, and `EV_FF` writes invoking playback/gain/autocenter callbacks.

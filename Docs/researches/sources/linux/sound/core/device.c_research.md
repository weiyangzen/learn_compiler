# Research: sources/linux/sound/core/device.c

## Purpose
This file implements ALSA card-owned device component management. It lets subsystems attach objects to a `snd_card`, then register, disconnect, and free them in deterministic order during card lifetime transitions.

## Important APIs/Data Structures
The central structure is `struct snd_device`, whose important fields are `type`, `state`, `device_data`, and callback table `snd_device_ops`. Public APIs include `snd_device_new()`, `snd_device_register()`, `snd_device_disconnect()`, `snd_device_free()`, plus card-wide helpers `snd_device_register_all()`, `snd_device_disconnect_all()`, and `snd_device_free_all()`.

## Control Flow
`snd_device_new()` allocates a component in `SNDRV_DEV_BUILD` state and inserts it into `card->devices` sorted by device type. Registration calls the optional `dev_register` callback and moves to `SNDRV_DEV_REGISTERED`. Disconnect runs `dev_disconnect` only for registered devices and marks them disconnected. Free unlinks the list node, disconnects if needed, invokes `dev_free`, and frees the wrapper.

## Dependencies
It depends on `struct snd_card` ownership, Linux list primitives, ALSA device type ordering, and callback implementations supplied by individual ALSA subsystems.

## Integration Points
Card creation in `init.c` uses this layer to register all card components late in initialization and to tear them down during disconnect/free. `hwdep.c`, `jack.c`, control devices, and low-level drivers register through it.

## Risks
`device_data` pointer identity is the lookup key and must remain unique and stable. Device type ordering affects teardown: `snd_device_free_all()` intentionally delays control and low-level devices. Callback failures are logged but generally do not stop teardown, so subsystem callbacks must be robust.

## Test/Build Signals
Runtime validation is successful card registration/free under probe failure, hot-unplug, and module unload. Debug logs for "device not found", "disconnect failure", or "free failure" indicate integration problems.

# Research: sources/linux/sound/core/hwdep.c

## Purpose
This file implements ALSA's hardware-dependent character-device layer. It exposes driver-specific read/write/ioctl/mmap operations while still using ALSA card lifetime, minor registration, proc listing, and control-device discovery.

## Important APIs/Data Structures
The central object is `struct snd_hwdep`, with card/device identity, operation callbacks, open serialization, DSP-loaded bitmask, and optional OSS registration fields. Public creation uses `snd_hwdep_new()`. File operations include `snd_hwdep_open()`, `read`, `write`, `poll`, `ioctl`, `mmap`, and `release`. Control ioctls are handled by `snd_hwdep_control_ioctl()`.

## Control Flow
Drivers create a hwdep object, fill `hwdep->ops`, and attach it as an ALSA device. Registration adds it to the global `snd_hwdep_devices` list and registers the ALSA minor, optionally also an OSS direct-FM minor. Open resolves the minor, pins the card module, waits if the hwdep is exclusive and busy, calls driver open, attaches the file to the card monitor list, and increments `used`. Release calls driver release, decrements use, wakes waiters, removes the card file, and drops the module. DSP ioctls report status and load images, preventing duplicate loads per 0..31 index.

## Dependencies
It depends on ALSA minor lookup/registration, card file monitoring, control ioctl registration, optional compat code from `hwdep_compat.c`, and optional proc/OSS emulation.

## Integration Points
It registers control-level hwdep enumeration/info ioctls so users can discover hwdep devices through the main control device. `snd_device_new()` ties hwdep registration and disconnection to card lifetime.

## Risks
Exclusive open wait handling must wake on release and disconnect. DSP load state is a bitmask limited to 32 images. Device list operations are protected by `register_mutex`; missing that lock risks stale discovery or unregister races.

## Test/Build Signals
Runtime signals include `/proc/asound/hwdep` entries, working `SNDRV_CTL_IOCTL_HWDEP_NEXT_DEVICE` and `INFO`, open/release under hot-unplug, and compat DSP load tests when `CONFIG_COMPAT` is enabled.

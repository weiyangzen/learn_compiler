# Research: sources/linux/sound/firewire/dice/dice-hwdep.c

## Purpose
This file exposes DICE ALSA hwdep functionality for FireWire node info, stream lock notifications, user-space locking, and DICE device notifications.

## Important APIs/Data Structures
`hwdep_read()` emits either `SNDRV_FIREWIRE_EVENT_LOCK_STATUS` or `SNDRV_FIREWIRE_EVENT_DICE_NOTIFICATION`. `hwdep_get_info()` fills `snd_firewire_get_info`. Lock functions use `dev_lock_count`, with negative values for user-space ownership.

## Control Flow
Reads wait until a lock-status change or DICE notification bits are pending. Poll reports readability for either condition. Ioctls handle GET_INFO, LOCK, and UNLOCK. Release clears any user-space lock left open.

## Dependencies
The file depends on ALSA hwdep, FireWire UAPI events, spinlocks, wait queues, compat ioctl handling, and notification bits populated by `dice-transaction.c`.

## Integration Points
Transaction notification callbacks wake this interface. PCM/MIDI stream locks also wake it. User-space tools can monitor DICE asynchronous events and coordinate exclusive access.

## Risks
Only one event class is returned per read; lock changes take priority over notification bits. Lost wakeups would make user-space wait indefinitely, so state is protected by the spinlock.

## Test/Build Signals
Runtime signals include hwdep creation with `SNDRV_HWDEP_IFACE_FW_DICE`, readable notifications after device writes, GET_INFO success, and correct lock rejection while streams are active.

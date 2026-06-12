# Research: sources/linux/sound/firewire/digi00x/digi00x-hwdep.c

## Purpose
This file exposes Digi00x ALSA hwdep functionality for FireWire node info, stream lock notifications, user-space locking, and asynchronous Digi00x messages.

## Important APIs/Data Structures
`hwdep_read()` emits either `SNDRV_FIREWIRE_EVENT_LOCK_STATUS` or `SNDRV_FIREWIRE_EVENT_DIGI00X_MESSAGE`. `hwdep_get_info()` fills `snd_firewire_get_info` with Digi00x type, card index, GUID, and device name. Lock functions manage `dev_lock_count`.

## Control Flow
Reads wait until either `dev_lock_changed` or `msg` is set. Poll reports readability for the same conditions. Ioctls handle GET_INFO, LOCK, and UNLOCK. Release clears a lingering user-space lock.

## Dependencies
The file depends on `digi00x.h`, ALSA hwdep APIs, FireWire UAPI event structures, spinlocks, wait queues, signal handling, and compat ioctl support.

## Integration Points
Digi00x transaction/message handling populates `msg` and wakes `hwdep_wait`. PCM/MIDI stream locks also notify this hwdep device. User space can monitor device-specific async messages.

## Risks
Lock events take priority over asynchronous messages on read. The file assumes `msg` holds one pending message value, so newer messages can overwrite older ones if producer logic does not queue them.

## Test/Build Signals
Runtime signals include hwdep creation with `SNDRV_HWDEP_IFACE_FW_DIGI00X`, GET_INFO ioctl success, poll/read wakeups for stream lock changes and Digi00x messages, and lock/unlock behavior.

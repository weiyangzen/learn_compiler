# Research: sources/linux/sound/firewire/bebob/bebob_hwdep.c

## Purpose
This file exposes BeBoB-specific ALSA hwdep functionality for FireWire node information, stream lock notifications, and user-space stream locking.

## Important APIs/Data Structures
`hwdep_read()` returns `SNDRV_FIREWIRE_EVENT_LOCK_STATUS` events. `hwdep_get_info()` fills `snd_firewire_get_info` with type, card index, GUID, and device name. `hwdep_lock()` and `hwdep_unlock()` manage `dev_lock_count`, using negative values for user-space ownership.

## Control Flow
Readers sleep on `hwdep_wait` until `dev_lock_changed` is set, then copy one event to user space. Poll reports readability on pending lock changes. Ioctls dispatch GET_INFO, LOCK, and UNLOCK. Release clears a user-space lock left by a closing file.

## Dependencies
The implementation depends on ALSA hwdep, FireWire UAPI event structures, Linux wait queues, spinlocks, compat ioctl support, and `struct snd_bebob` lock fields.

## Integration Points
PCM and MIDI stream opens call `snd_bebob_stream_lock_try()` and generate lock status changes observed here. User-space control tools can lock the device to prevent kernel streaming while using external FireWire stacks.

## Risks
Lock state is shared across kernel streaming and user-space access. Failing to clear negative lock state on release would block normal ALSA operation. `hwdep_read()` only reports lock status, not arbitrary device events.

## Test/Build Signals
Build requires `SNDRV_HWDEP_IFACE_FW_BEBOB` and FireWire UAPI definitions. Runtime signals include successful hwdep creation, GET_INFO ioctl output, poll wakeups on stream start/stop, and correct lock rejection when busy.

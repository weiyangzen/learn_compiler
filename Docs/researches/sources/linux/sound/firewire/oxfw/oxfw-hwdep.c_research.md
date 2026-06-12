# Research: sources/linux/sound/firewire/oxfw/oxfw-hwdep.c

## Purpose
This file creates the OXFW ALSA hwdep device used by userspace to query FireWire node information, receive stream-lock status notifications, and take/release an exclusive userspace lock.

## Important APIs/Data Structures
The exported API is `snd_oxfw_create_hwdep()`. Internal operations implement `read`, `poll`, `release`, `ioctl`, and optional compat ioctl for `struct snd_hwdep_ops`. It uses `struct snd_oxfw` fields `dev_lock_count`, `dev_lock_changed`, `hwdep_wait`, and `lock`.

## Control Flow
`hwdep_read()` waits until `dev_lock_changed` is set, then copies a `SNDRV_FIREWIRE_EVENT_LOCK_STATUS` event to userspace and clears the flag. `poll()` reports readable when the flag is set. `ioctl()` handles GET_INFO, LOCK, and UNLOCK. Release clears a held userspace lock represented by `dev_lock_count == -1`.

## Dependencies
The file depends on ALSA hwdep APIs, FireWire device metadata, Linux wait queues, spinlocks, polling, compat pointer conversion, and UAPI event/ioctl structures.

## Integration Points
`oxfw.c` creates the hwdep device after PCM/MIDI setup. `oxfw-stream.c` updates lock state when kernel PCM/MIDI users open or close streams. Userspace can use the lock to coordinate with FFADO/JACK-style access.

## Risks
The read path blocks until a lock change and reports only lock status, not stream errors. Userspace lock state is encoded in the same counter as kernel users, so all callers must follow the convention that negative means userspace-owned.

## Test/Build Signals
No local tests exist. Runtime signals include GET_INFO returning correct GUID/card data, poll/read waking on stream open/close, and LOCK returning `-EBUSY` while kernel streams are active.

# Research: sources/linux/sound/firewire/tascam/tascam-hwdep.c

## Purpose
This file creates the TASCAM ALSA hwdep interface for FireWire node info, stream lock notifications, control-change event reads, userspace locking, and state snapshots.

## Important APIs/Data Structures
The exported API is `snd_tscm_create_hwdep_device()`. It implements `struct snd_hwdep_ops` methods for read, poll, release, ioctl, and compat ioctl. It uses `dev_lock_count`, `dev_lock_changed`, `hwdep_wait`, `state`, and the `queue` ring in `struct snd_tscm`.

## Control Flow
`hwdep_read()` waits until either lock status changed or control-change events are queued. It then copies either a lock-status event or a typed batch of `snd_firewire_tascam_change` records to userspace. `poll()` reports readability for either condition. `ioctl()` handles GET_INFO, LOCK, UNLOCK, and TASCAM_STATE. Release clears a held userspace lock.

## Dependencies
The file depends on ALSA hwdep APIs, FireWire device metadata, Linux wait queues/spinlocks/polling, compat helpers, and TASCAM UAPI event structures.

## Integration Points
`tascam.c` creates this after PCM and MIDI devices. `tascam-stream.c` updates lock status. `amdtp-tascam.c` writes state changes into the queue and wakes `hwdep_wait`.

## Risks
The queue reader releases and reacquires the spinlock while copying to userspace; state can advance concurrently, although positions are updated carefully. Event batches require enough userspace buffer for the type plus at least one entry. The lock convention relies on `-1` representing userspace ownership.

## Test/Build Signals
No local tests exist. Runtime validation includes GET_INFO, TASCAM_STATE snapshots, blocking read/poll wakeups for lock and control events, and LOCK/UNLOCK behavior during PCM use.

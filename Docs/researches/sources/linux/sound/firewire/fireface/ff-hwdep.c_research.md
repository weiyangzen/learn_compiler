# Research: sources/linux/sound/firewire/fireface/ff-hwdep.c

## Purpose

Creates the Fireface ALSA hwdep interface for FireWire node info, stream lock/unlock, lock-status notifications, and protocol-specific asynchronous messages.

## Important APIs and Data Structures

Key callbacks are `hwdep_read()`, `hwdep_poll()`, `hwdep_ioctl()`, `hwdep_lock()`, `hwdep_unlock()`, and `snd_ff_create_hwdep_devices()`. It uses protocol callbacks `has_msg()` and `copy_msg_to_user()` when a Fireface model exposes extra events.

## Control Flow

Reads wait until the device lock state changes or a protocol message is available. Lock events are copied directly; protocol messages are copied via model-specific callbacks with the spinlock released around user memory access. IOCTLs expose card info and exclusive stream locking.

## Dependencies

Depends on `ff.h`, ALSA hwdep, FireWire UAPI event structs, and model protocol callbacks from former/latter implementations.

## Integration Points

Integrates userspace control applications with stream locking and FF400-style message notifications while sharing `dev_lock_count` with PCM/MIDI open paths.

## Risks

Lock state can be user-owned with `dev_lock_count == -1`; PCM/MIDI opens must respect that. Protocol copy callbacks must preserve lock semantics while handling user faults.

## Test and Build Signals

Signals include hwdep creation with `SNDRV_HWDEP_IFACE_FW_FIREFACE`, poll/read wakeups on lock changes, correct `GET_INFO`, and lock/unlock behavior under concurrent PCM access.

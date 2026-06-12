# Research: sources/linux/sound/firewire/fireworks/fireworks_hwdep.c

## Purpose

Implements the Fireworks ALSA hwdep interface for node info, stream locking, EFW command submission from userspace, and queued EFW response delivery.

## Important APIs and Data Structures

Key callbacks are `hwdep_read()`, `hwdep_write()`, `hwdep_poll()`, `hwdep_ioctl()`, `hwdep_lock()`, `hwdep_unlock()`, and `snd_efw_create_hwdep_device()`. It reads from the per-device response ring buffer and writes user commands via `snd_efw_transaction_cmd()`.

## Control Flow

Reads wait for either lock-status changes or queued responses. Lock reads emit a lock event; response reads prepend an EFW response event type and copy as many complete responses as fit. Writes validate size and userspace sequence range before sending a block write command.

## Dependencies

Depends on ALSA hwdep, FireWire UAPI event structs, Fireworks transaction transport, and the response buffer maintained by `fireworks_transaction.c`.

## Integration Points

This is the userspace control and monitoring bridge for Fireworks firmware commands, sharing stream lock state with PCM/MIDI open paths.

## Risks

The response ring can be read nearly simultaneously by multiple tasks with last-reader pull position semantics. User commands are limited to user sequence numbers to avoid colliding with kernel transactions. Copying while temporarily dropping the spinlock requires careful pointer handling.

## Test and Build Signals

Signals include hwdep creation with `SNDRV_HWDEP_IFACE_FW_FIREWORKS`, poll/read wakeups for responses and lock events, successful `GET_INFO`, lock/unlock behavior, and user command writes reaching the device.

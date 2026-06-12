# Research: sources/linux/sound/firewire/motu/motu-hwdep.c

## Purpose

Creates the MOTU ALSA hwdep interface for FireWire node info, stream locking, notifications, register-DSP change events, and DSP meter/parameter ioctls.

## Important APIs and Data Structures

Important callbacks are `hwdep_read()`, `hwdep_poll()`, `hwdep_ioctl()`, lock/unlock/release helpers, and `snd_motu_create_hwdep_device()`. It uses `motu->msg`, `dev_lock_changed`, register-DSP parser event APIs, and command/register DSP meter copy APIs.

## Control Flow

Reads wait for a lock event, notification message, or register-DSP event. It emits the appropriate FireWire event union, copying batches of register-DSP change events when available. IOCTLs return node info, lock state changes, and DSP meter/parameter snapshots depending on spec flags.

## Dependencies

Depends on `motu.h`, ALSA hwdep, FireWire UAPI structures, and MOTU DSP parser functions.

## Integration Points

Integrates userspace control/monitoring tools with MOTU stream locking and DSP state exported by packet parsers and transaction handlers.

## Risks

DSP ioctls must reject unsupported spec flags. `has_dsp_event()` only checks register-DSP events, while command-DSP meters are ioctl snapshots. Read batching must handle small user buffers correctly.

## Test and Build Signals

Signals include hwdep creation with `SNDRV_HWDEP_IFACE_FW_MOTU`, poll/read wakeups for lock/message/DSP events, correct info GUID, and successful supported DSP ioctls.

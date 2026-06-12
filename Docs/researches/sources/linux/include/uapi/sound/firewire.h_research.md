# Research: sources/linux/include/uapi/sound/firewire.h

## Purpose
This header defines ALSA FireWire hwdep UAPI event and ioctl structures for DICE, Fireworks, BeBoB, OXFW, Digi00x, Tascam, MOTU, and Fireface devices. It exposes asynchronous event records, device info, stream locking, Tascam state, MOTU DSP meters, and MOTU DSP parameter snapshots.

## Important APIs and Data Structures
Event type constants include lock status, DICE notifications, EFW responses, Digi00x messages, MOTU notifications, Tascam controls, MOTU register-DSP changes, and Fireface 400 messages. Events are represented by per-type structs and `union snd_firewire_event`, with several flexible arrays for variable-length messages.

IOCTLs include `SNDRV_FIREWIRE_IOCTL_GET_INFO`, `LOCK`, `UNLOCK`, `TASCAM_STATE`, `MOTU_REGISTER_DSP_METER`, `MOTU_COMMAND_DSP_METER`, and `MOTU_REGISTER_DSP_PARAMETER`. Device type constants map to FireWire driver families. MOTU structures define fixed meter and parameter arrays for register-controlled and command-controlled DSP models.

## Control Flow
Userspace opens the hwdep node, reads event records to receive asynchronous device notifications, and uses IOCTLs for device metadata, exclusive lock/unlock around streaming-sensitive operations, and model-specific state snapshots. MOTU control flows differ between register-DSP models and command-DSP models, with separate meter/parameter structures.

## Dependencies
It includes `linux/ioctl.h` and `linux/types.h`. Some event payloads use big-endian FireWire transaction fields (`__be32`), while MOTU command-DSP meters expose `float` in userspace and `__u32` in kernel.

## Integration Points
The file integrates with ALSA hwdep FireWire drivers and userspace mixers/control panels for supported professional audio interfaces. It bridges kernel-collected isochronous/asynchronous device messages to user applications.

## Risks
Many records are model-specific and variable length, so userspace must dispatch by event type and validate the read size before accessing flexible arrays. `LOCK` can fail with `-EBUSY` while streaming, so control apps need retry or user-visible failure handling. The kernel/userspace type difference for MOTU float data must preserve 32-bit storage exactly.

## Test and Build Signals
Tests should compile userspace event readers, query device info, lock/unlock when idle, and read known event samples for each supported type. MOTU tests should validate fixed meter array sizes and parameter snapshots; Fireface 400 tests should handle multiple timestamped messages.

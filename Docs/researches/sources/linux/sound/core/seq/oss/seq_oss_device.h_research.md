# Research: sources/linux/sound/core/seq/oss/seq_oss_device.h

Purpose

This header defines the shared OSS sequencer emulation device state, constants, mode helpers, and cross-file function prototypes. It is the central local contract for the `seq_oss` implementation files.

Important APIs/Data Structures

- Limits include `SNDRV_SEQ_OSS_MAX_CLIENTS`, `SNDRV_SEQ_OSS_MAX_SYNTH_DEVS`, and `SNDRV_SEQ_OSS_MAX_MIDI_DEVS`.
- Version and proc constants identify the OSS emulation interface.
- `struct seq_oss_chinfo` tracks per-channel note and velocity.
- `struct seq_oss_synthinfo` tracks per-open synth mapping, voices, MIDI mapping, and channel state.
- `struct seq_oss_devinfo` stores one open application session: ALSA client/port/queue IDs, mode flags, synth and MIDI tables, read/write queues, timer, and source address.
- Inline helpers dispatch sequencer events, issue kernel-client control ioctls, and fill common event addresses.

Control Flow

Implementation files include this header to share the session object. Open paths allocate and initialize `seq_oss_devinfo`; read/write/ioctl/timer/MIDI/synth helpers mutate fields during the session; release paths reset queues, close mapped devices, detach ports, delete queues, and free the object through port callbacks.

Dependencies

It includes Linux wait/sched/slab headers, ALSA core, OSS sequencer, RawMIDI, sequencer kernel, proc info, and the main sequencer client manager header.

Integration Points

The header binds all OSS emulation units together: registration (`seq_oss.c`), session lifecycle (`seq_oss_init.c`), event conversion (`seq_oss_event.c`), read/write (`seq_oss_rw.c`), ioctl, MIDI, synth, timer, and queue files. It also calls into `snd_seq_kernel_client_dispatch` and `snd_seq_kernel_client_ioctl` from the core sequencer manager.

Risks

Because `seq_oss_devinfo` is shared broadly, field lifetime and ownership must stay clear. Mode macros must match the meaning of `file_mode`, and inline dispatch/control helpers assume `cseq`, `queue`, and `addr` are initialized. Limit constants affect array bounds across MIDI and synth mapping.

Test/Build Signals

Compilation of all OSS sequencer objects is the primary signal. Runtime open/close with read-only, write-only, read/write, blocking, and nonblocking modes validates that shared flags and session fields are interpreted consistently.

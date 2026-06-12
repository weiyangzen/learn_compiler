# Research: sources/linux/sound/core/seq/oss/seq_oss_midi.h

Purpose

This header declares the OSS MIDI mapping interface used by the OSS sequencer compatibility layer.

Important APIs/Data Structures

- Declares lifecycle helpers for MIDI table initialization, per-session setup/cleanup, open/close, and open-all behavior.
- Declares reset, lookup, new-port, exit-port, and clear-all hooks.
- Declares event and byte I/O helpers such as `snd_seq_oss_midi_putc` and `snd_seq_oss_midi_input`.
- Declares info/proc helpers for OSS `midi_info` and filemode reporting.

Control Flow

`seq_oss_init.c` calls setup and lookup helpers during client/session lifecycle. Event and read/write paths call output/input helpers when OSS events target a MIDI device. Ioctl/proc paths use the info helpers.

Dependencies

It includes `seq_oss_device.h`, which provides `struct seq_oss_devinfo`, ALSA sequencer address types, and OSS ABI includes.

Integration Points

This header is the local contract between `seq_oss_midi.c` and `seq_oss_init.c`, `seq_oss_event.c`, `seq_oss_ioctl.c`, `seq_oss_rw.c`, and `seq_oss_synth.c`.

Risks

The API accepts integer OSS device IDs in many functions, so callers and implementation must agree on bounds and mapping semantics. Input helpers must only be used when a read queue exists.

Test/Build Signals

Successful compilation of all OSS sequencer objects verifies prototypes. Runtime signals are valid MIDI discovery, info queries, open/close, input readback, and output dispatch through mapped ALSA ports.

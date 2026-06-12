# Research: sources/linux/sound/core/seq/oss/seq_oss_synth.h

Purpose

This header declares the OSS synth-device interface used by the OSS sequencer emulation layer.

Important APIs/Data Structures

- Declares module-level init, sequencer-device probe/remove, per-session setup/setup_midi/cleanup, reset, patch loading, sysex, address lookup, ioctl, raw event handling, and `synth_info` creation.
- Uses `struct seq_oss_synthinfo` and `struct seq_oss_devinfo` from `seq_oss_device.h`.

Control Flow

Registration code calls init/probe/remove. Session lifecycle calls setup and cleanup. Write/event/ioctl code calls address, raw, sysex, patch, reset, and info helpers as OSS commands target synth devices.

Dependencies

It includes `seq_oss_device.h` for shared session and synth data and ALSA sequencer types. It also relies on OSS synth structures from ALSA headers included there.

Integration Points

Consumed by `seq_oss.c`, `seq_oss_init.c`, `seq_oss_event.c`, `seq_oss_ioctl.c`, `seq_oss_rw.c`, and `seq_oss_synth.c`.

Risks

Callers pass integer synth indexes and user pointers; implementation must validate both. The header separates MIDI-mapped synth setup from normal synth setup, so callers must choose the right path for `/dev/music` versus `/dev/sequencer`.

Test/Build Signals

Compiling all OSS sequencer objects validates the declared interfaces. Runtime tests should verify synth discovery, info queries, patch loading, raw events, sysex, and reset across both native synth and MIDI-mapped devices.

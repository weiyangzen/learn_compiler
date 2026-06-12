# Research: sources/linux/sound/core/seq/oss/seq_oss_synth.c

Purpose

This file manages OSS synthesizer-device registration and per-session synth mappings. It exposes ALSA sequencer synth devices, provides a pseudo synth for MIDI mapping, handles patch loading, sysex/raw events, resets, ioctl forwarding, and synth info reporting.

Important APIs/Data Structures

- `struct seq_oss_synth` tracks registered synth devices, ALSA addresses, operation callbacks, private data, name, use lock, and registration index.
- Global state includes `synth_devs`, `max_synth_devs`, `midi_synth_dev`, and `register_lock`.
- Public APIs include synth init, probe/remove, setup/setup_midi/cleanup, reset, load_patch, info lookup, sysex, address resolution, ioctl, raw_event, and make_info.
- `struct seq_oss_synthinfo` in `seq_oss_device.h` stores per-open channel and voice state.

Control Flow

The module registers a sequencer-device driver; probe adds compatible synth devices into the table and remove marks them unavailable after use locks drain. Per-open setup creates `seq_oss_synthinfo` entries for registered synths, and music-mode setup can map MIDI devices as synth targets. Event paths resolve destinations, call synth callbacks for raw/sysex/patch/ioctl operations, and reset per-channel state on cleanup/reset.

Dependencies

It depends on shared OSS device state, MIDI mapping helpers, use locks, ALSA sequencer-device registration data, Linux module/init/slab/nospec helpers, and OSS synth ABI structures.

Integration Points

`seq_oss.c` registers the synth driver and calls synth init. `seq_oss_init.c` calls per-session setup/cleanup/reset. `seq_oss_event.c`, `seq_oss_rw.c`, and `seq_oss_ioctl.c` use synth helpers to route events, load patches, and answer info/ioctl requests.

Risks

Device removal must wait for users to release references. Mapping MIDI devices as synths complicates index interpretation. Patch load copies data from userspace and delegates to driver callbacks, so size and format validation matter. Channel state must remain consistent across note on/off and reset.

Test/Build Signals

Build `snd-seq-oss` with synth registration support. Runtime tests should load/unload synth devices, query synth info, send notes/controllers/sysex/raw events, load patches, reset sessions, and exercise MIDI-as-synth mapping in music mode.

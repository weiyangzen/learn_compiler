# Research: sources/linux/sound/core/seq/Kconfig

Purpose

This Kconfig file defines build-time feature switches for the ALSA sequencer subsystem, dummy sequencer client, OSS sequencer emulation, MIDI event helpers, MIDI/UMP support, and the default sequencer timer backend.

Important APIs/Data Structures

- `SND_SEQUENCER` is the parent tristate and selects `SND_TIMER` and `SND_SEQ_DEVICE`.
- `SND_SEQ_DUMMY` enables the MIDI-through dummy client.
- `SND_SEQUENCER_OSS` enables `/dev/sequencer` and `/dev/music` emulation, depends on `SND_OSSEMUL`, and selects `SND_SEQ_MIDI_EVENT`.
- `SND_SEQ_HRTIMER_DEFAULT` controls whether HR timer is the default sequencer timer class.
- `SND_SEQ_MIDI`, `SND_SEQ_MIDI_EMUL`, `SND_SEQ_VIRMIDI`, `SND_SEQ_UMP`, and `SND_SEQ_UMP_CLIENT` gate optional sequencer clients and conversion support.

Control Flow

The file first offers `SND_SEQUENCER`; all other entries are nested under `if SND_SEQUENCER`. Selection and dependency clauses determine which objects in the sequencer Makefiles are compiled. Help text describes module names for user-selectable tristate features.

Dependencies

It depends on broader ALSA symbols such as `SND_TIMER`, `SND_SEQ_DEVICE`, `SND_OSSEMUL`, `SND_HRTIMER`, `SND_RAWMIDI`, and `SND_UMP`. The Makefiles in this group consume the resulting configuration symbols.

Integration Points

The primary integration points are `sources/linux/sound/core/seq/Makefile` and `sources/linux/sound/core/seq/oss/Makefile`, which map these symbols to objects. The options also affect module aliases and runtime availability of sequencer device nodes and kernel clients.

Risks

Incorrect `select` or `depends on` relationships can produce missing-symbol build failures or expose features without required support code. Changing default timer behavior affects runtime timing semantics. OSS emulation depends on legacy userspace ABI expectations, so gating it incorrectly can break old applications.

Test/Build Signals

Useful build signals are allmodconfig coverage, minimal builds with only `SND_SEQUENCER`, builds with `SND_SEQUENCER_OSS=m`, and UMP-enabled configurations. Runtime signals include module availability for `snd-seq`, `snd-seq-dummy`, and `snd-seq-oss` according to selected tristate values.

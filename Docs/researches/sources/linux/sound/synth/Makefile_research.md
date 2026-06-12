# Research: sources/linux/sound/synth/Makefile

## Purpose
Builds shared ALSA synthesizer support, including utility memory support for selected drivers and the EMUX subtree when the ALSA sequencer is enabled.

## Important APIs/data structures
- `snd-util-mem-y := util_mem.o` defines the utility-memory object.
- `obj-$(CONFIG_SND_EMU10K1)`, `obj-$(CONFIG_SND_TRIDENT)`, and `obj-$(CONFIG_SND_SBAWE_SEQ)` all add `snd-util-mem.o`.
- `obj-$(CONFIG_SND_SEQUENCER) += emux/` descends into the EMUX synth subdirectory.

## Control flow
- The kernel build visits `sound/synth/emux/` only when `CONFIG_SND_SEQUENCER` is enabled.
- Utility memory support is linked for drivers that need wavetable/sample memory management.

## Dependencies
- Depends on Kconfig symbols for EMU10K1, Trident, SBAWE sequencer, and ALSA sequencer.

## Integration points
- The EMUX subdirectory has its own `CONFIG_SND_SYNTH_EMUX` gate.
- `snd-util-mem.o` is used by synth drivers that manage sample memory.

## Risks
- `CONFIG_SND_SYNTH_EMUX` alone is insufficient if the top-level `CONFIG_SND_SEQUENCER` does not include the subdirectory.
- Multiple symbols can request `snd-util-mem.o`; the build system handles this, but source changes there affect several drivers.

## Test/build signals
- With `CONFIG_SND_SEQUENCER=y/m`, the build should recurse into `sound/synth/emux`.
- With one of the listed driver symbols enabled, `snd-util-mem.o` should be produced.

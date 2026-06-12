# Research: sources/linux/sound/isa/sb/emu8000_local.h

## Purpose
`emu8000_local.h` is the internal header shared by EMU8000 synth support files. It declares cross-file callbacks for SoundFont sample loading, Emux operator setup, and PCM device creation.

## Important APIs/Data Structures
The header declares `snd_emu8000_sample_new()`, `snd_emu8000_sample_free()`, `snd_emu8000_sample_reset()`, `snd_emu8000_ops_setup()`, and `snd_emu8000_pcm_new()`. It includes ALSA core, public EMU8000, and EMU8000 register headers, making `struct snd_emu8000`, `struct snd_emux`, `struct snd_sf_sample`, and register macros available to local source files.

## Control Flow
The header itself has no runtime flow. Its prototypes define the file-to-file call graph: `emu8000_synth.c` creates Emux and calls `snd_emu8000_ops_setup()`, the installed callbacks call sample functions in `emu8000_patch.c`, and synth probe optionally creates PCM playback through `snd_emu8000_pcm_new()`.

## Dependencies
It depends on Linux wait/sched/slab headers and ALSA EMU8000 public definitions. It is only intended for local SB/EMU8000 implementation files, not as a broad public API.

## Integration Points
Included by `emu8000_callback.c`, `emu8000_patch.c`, `emu8000_pcm.c`, and `emu8000_synth.c`. It keeps the EMU8000 synth module split into focused implementation files while sharing internal prototypes.

## Risks
Prototype drift between this header and implementation files would break the EMU8000 synth build. Because it includes public EMU8000 register definitions, local files may rely on many implicit macros not visible from the prototypes alone.

## Test/Build Signals
Successful compilation of the EMU8000 synth object group validates this header. Runtime signals are indirect: Emux registration, sample loading, sample reset/free, and PCM creation all require these declarations to match implementations.

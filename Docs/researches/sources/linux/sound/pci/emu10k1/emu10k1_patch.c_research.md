# Research: sources/linux/sound/pci/emu10k1/emu10k1_patch.c

## Purpose
This file implements SoundFont sample allocation and release callbacks for the EMU10K1 wavetable synth. It copies user-provided sample data into synth memory, adds required blank samples, handles 8/16-bit signedness conversion, and adjusts loop metadata.

## Important APIs/Data Structures
The important functions are `snd_emu10k1_sample_new()` and `snd_emu10k1_sample_free()`. Important constants are `BLANK_LOOP_START`, `BLANK_LOOP_END`, `BLANK_LOOP_SIZE`, and `BLANK_HEAD_SIZE`. Key data structures are `struct snd_emux`, `struct snd_sf_sample`, `struct snd_util_memhdr`, and EMU10K1 synth memory blocks.

## Control Flow
`snd_emu10k1_sample_new()` validates inputs, warns on unsupported bidirectional/reverse loops, chooses byte shift/fill/xor based on 8-bit and unsigned flags, computes true sample size including blank head and optional blank loop, adjusts sample offsets, unrolls loops until loop end is beyond the cache-size threshold, allocates synth memory, writes blank head samples, copies user data with conversion, optionally repeats loop data, clears the remaining area, and returns. On copy failure it frees the allocated block and returns `-EFAULT`. `snd_emu10k1_sample_free()` frees an existing sample block.

## Dependencies
This file depends on `emu10k1_synth_local.h`, ALSA SoundFont/emux structures, and EMU10K1 synth memory helpers such as `snd_emu10k1_synth_alloc()`, `snd_emu10k1_synth_copy_from_user()`, `snd_emu10k1_synth_memset()`, and `snd_emu10k1_synth_free()`.

## Integration Points
`emu10k1_callback.c` references these functions in the `snd_emux_operators` table. The synth driver uses them when userspace loads or unloads SoundFont patches through ALSA emux/hwdep paths.

## Risks
Loop metadata is mutated in place, so callers rely on the adjusted offsets after load. The function accepts unsupported loop modes for compatibility but only warns. User copy failures must clean up allocated synth memory to avoid leaks. Size arithmetic must remain consistent with 8-bit versus 16-bit samples.

## Test/Build Signals
Build with the EMU10K1 sequencer synth module. Runtime signals include loading 8-bit and 16-bit SoundFonts, unsigned conversion correctness, looped and single-shot samples, allocation failure behavior, and cleanup on sample unload.

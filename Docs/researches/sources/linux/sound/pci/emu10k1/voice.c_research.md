# Research: sources/linux/sound/pci/emu10k1/voice.c

## Purpose
`voice.c` implements EMU10K1 hardware voice allocation and freeing. It manages the `emu->voices[]` pool, enforces hardware alignment for multi-voice stereo allocations, supports round-robin allocation, and can reclaim synth voices for PCM users.

## Important APIs and Data Structures
- Public APIs: `snd_emu10k1_voice_alloc()` and `snd_emu10k1_voice_free()`, both exported.
- Internal helpers: `voice_alloc()` and `voice_free()`.
- State lives in `struct snd_emu10k1`: `voices`, `next_free_voice`, `voice_lock`, and optional `get_synth_voice` callback.
- Per-voice fields used here include `use`, `epcm`, `last`, `dirty`, `interrupt`, and `number`.

## Control Flow
`voice_alloc()` scans from `emu->next_free_voice` around the `NUM_G` hardware voice pool. Allocations requesting more than one adjacent voice must start on an even voice number because stereo hardware voices need even/odd alignment. The scan skips over occupied ranges, marks the requested voices with the allocation type and owner PCM pointer, marks the final voice with `last`, returns the first voice, and advances the round-robin cursor.

`snd_emu10k1_voice_alloc()` validates arguments, holds `voice_lock`, and allocates `channels` groups, each containing `count` adjacent voices. If allocation fails for non-synth users and `emu->get_synth_voice` exists, it asks the synth layer for a reclaimable voice, frees it, and retries. If the full request cannot be satisfied, it frees all partially allocated groups before returning the error.

`snd_emu10k1_voice_free()` walks from the supplied voice until it sees the `last` marker, reinitializing dirty voices through `snd_emu10k1_voice_init()`, clearing interrupt callbacks, type, owner, dirty, and last flags.

## Dependencies
This file depends on EMU voice definitions from `<sound/emu10k1.h>`, the hardware voice count `NUM_G`, exported symbol support, and the voice reset helper `snd_emu10k1_voice_init()` defined elsewhere. It uses `voice_lock` with IRQ save to serialize allocation against IRQ and PCM activity.

## Integration Points
PCM setup in `emupcm.c` allocates playback, EFX, and extra interrupt voices through this API. Synth code can allocate synth voices and provide `get_synth_voice` for reclamation. The IRQ handler checks `voice->use` and `voice->interrupt`, so freeing a voice clears callback state before it can be reused.

## Risks
The `last` marker is the only boundary used by `snd_emu10k1_voice_free()`, so corruption can free too few or too many voices. Stereo alignment is enforced only when `number > 1`; callers must pass correct `count` and `channels` semantics. Allocation failure returns `-ENOMEM` even for resource contention. Reclaiming synth voices is invasive and depends on the synth layer choosing a safe victim.

## Test and Build Signals
Build coverage is part of the EMU10K1 core. Runtime signals include successful allocation for mono/stereo playback, multichannel EFX streams, and synth coexistence. Stress tests should repeatedly open many PCM substreams, verify no leaked active voices in the `voices` proc entry, and confirm dirty voices are reinitialized when freed.

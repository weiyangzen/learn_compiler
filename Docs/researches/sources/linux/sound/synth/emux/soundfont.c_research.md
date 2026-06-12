# Research: sources/linux/sound/synth/emux/soundfont.c

## Purpose
Implements the generic EMU soundfont loader/search layer used by drivers that accept OSS-style soundfont and GUS patch uploads. It manages soundfont objects, sample records, voice zones, preset hash entries, and conversion helpers for envelope/frequency parameters.

## Important APIs/data structures
Exports `snd_soundfont_load`, `snd_soundfont_load_guspatch`, `snd_soundfont_search_zone`, `snd_sf_new`, `snd_sf_free`, removal helpers, and parameter conversion helpers. Central structures are `struct snd_sf_list`, `struct snd_soundfont`, `struct snd_sf_zone`, `struct snd_sf_sample`, and callback hooks in `sflist->callback`.

## Control flow
`snd_soundfont_load` validates `soundfont_patch_info`, enforces the open client, then dispatches to open, load info, load sample data, map preset, probe, remove, or close. Closing rebuilds preset lookup tables. GUS patches create a shared font, sample, and zone in one path. Searches lock the list, resolve mapped presets recursively, and return matching velocity/key zones.

## Dependencies
Uses Linux user-copy, allocation, export, ALSA core, soundfont ABI, OSS legacy patch structures, `snd_util_memhdr`, and driver callbacks for actual sample allocation/free/reset.

## Integration points
Synth drivers provide `snd_sf_callback` implementations and call search during note playback. Sample data is delegated to hardware-specific callbacks; preset locks coordinate concurrent upload and playback lookup.

## Risks
User ABI parsing is length-sensitive. Preset alias recursion is capped but bad maps can hide instruments. Sample offsets are rebased and must match callback allocation semantics. Locking assumes search callers can tolerate zero results when presets are locked.

## Test/build signals
Build coverage comes from the ALSA synth/emux objects and exported symbols. Runtime signals are successful `sfxload`/GUS upload, correct preset lookup, no `-EFAULT`/`-EINVAL` on valid patches, and stable playback during remove/unlocked cleanup.

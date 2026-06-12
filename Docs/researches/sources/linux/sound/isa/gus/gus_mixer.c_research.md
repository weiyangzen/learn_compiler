# Research: sources/linux/sound/isa/gus/gus_mixer.c

## Purpose

`gus_mixer.c` registers ALSA mixer controls for the GF1 mixer latch and optional ICS2101 mixer chip. It exposes playback switches and volume controls used by classic GUS, MAX, Extreme, and InterWave-family cards.

## Important APIs/Data Structures

- `GF1_SINGLE()` defines boolean controls backed by bits in `gus->mix_cntrl_reg`.
- `ICS_DOUBLE()` defines stereo integer controls backed by `gus->gf1.ics_regs`.
- `snd_gf1_new_mixer()` adds the appropriate control set and updates ALSA component/mixer names.
- Control callbacks include `snd_gf1_get_single()`, `snd_gf1_put_single()`, `snd_ics_get_double()`, and `snd_ics_put_double()`.

## Control Flow

When a board calls `snd_gf1_new_mixer()`, the function adds an `ICS2101` component name if applicable and appends `GF1` or `ICS2101` to the mixer name. Non-ICS cards receive basic master/line/mic switches, with ESS-derived boards limited to master switch only. ICS cards receive master, synth, line, mic, and CD stereo volume controls plus switches.

Control writes update cached state under `reg_lock`, then program the GF1 mixer control port or ICS control/data ports. ICS writes account for flipped master/GF1 channel wiring on certain cards.

## Dependencies

- Uses ALSA control APIs and `struct snd_gus_card` mixer fields.
- Hardware I/O uses GF1 port macros and `reg_lock`.
- Board detection must set `ics_flag`, `ics_flipped`, and `ess_flag` correctly before mixer creation.

## Integration Points

- Called by board drivers after `snd_gus_initialize()`.
- Board-specific mixer code may rename controls after this file creates them, for example GUS MAX and Extreme mapping AUX/Synth names.
- ALSA component naming exposes ICS2101 presence to users and diagnostics.

## Risks

- Cached `ics_regs` must match hardware writes; failed or reordered writes can make get callbacks report stale but authoritative values.
- Control names are later renamed by board drivers, so changing default names can break rename paths.
- Direct port programming assumes the caller has a valid GF1 mixer region and correct card flags.

## Test/Build Signals

- Mixer enumeration should differ between plain GF1 and ICS-equipped boards.
- Set/get tests should verify switches, stereo volume ranges 0-127, and channel flip behavior.
- Board drivers that rename controls should still find the original names after changes.

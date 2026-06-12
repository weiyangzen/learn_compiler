# Research: sources/linux/include/sound/soundfont.h

## Purpose
Declares ALSA soundfont management structures and APIs for loading, organizing, searching, locking, and freeing synthesizer presets and samples.

## Important APIs/Data Structures
- Structures: `snd_sf_zone`, `soundfont_voice_info`, `snd_sf_sample`, `soundfont_sample_info`, `snd_util_memblk`, `snd_soundfont`, `snd_sf_callback`, `snd_util_memhdr`, `snd_sf_list`, `mutex`.
- Functions/helpers: `snd_soundfont_load`, `snd_soundfont_load_guspatch`, `snd_soundfont_close_check`, `snd_sf_free`, `snd_soundfont_remove_samples`, `snd_soundfont_remove_unlocked`, `snd_soundfont_search_zone`, `snd_sf_calc_parm_hold`, `snd_sf_calc_parm_attack`, `snd_sf_calc_parm_decay`, `snd_sf_linear_to_log`, `snd_soundfont_lock_preset`, and 1 more.
- Key macros/constants include `__SOUND_SOUNDFONT_H`, `SF_MAX_INSTRUMENTS`, `SF_MAX_PRESETS`, `SF_IS_DRUM_BANK`, `snd_sf_calc_parm_delay`.

## Control Flow
The header declares the state containers and public call sequence; driver code allocates the core structure, initializes hardware resources, registers ALSA devices, services interrupts or callbacks, then tears state down through the paired close/free helpers.

## Dependencies
Direct includes: `<sound/sfnt_info.h>`, `<sound/util_mem.h>`.

## Integration Points
Integrates legacy ALSA core facilities with card-specific drivers, exposing state objects and callback/prototype contracts used by PCM, mixer, MIDI, timer, and hardware interrupt code.

## Risks
The header is shared by multiple drivers, so changes to structs, constants, or prototypes can create build breaks or ABI mismatches in consumers. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build coverage comes from compiling the matching ALSA driver and any in-tree consumers. Runtime signals are successful probe/open/close flows and hardware behavior matching the declared constants and callbacks.

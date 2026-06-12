# Research: sources/linux/drivers/accessibility/speakup/speakup_dtlk.h

## Purpose
- Defines the DoubleTalk-family hardware constants and the parsed interrogation result structure shared by the DoubleTalk/LiteTalk Speakup drivers.
- It acts as the protocol description for those drivers rather than containing executable logic.

## Important APIs/Data Structures
- Important macros include `SYNTH_IO_EXTENT`, `SYNTH_CLEAR`, `TTS_READABLE`, `TTS_SPEAKING`, `TTS_SPEAKING2`, `TTS_WRITABLE`, `TTS_ALMOST_FULL`, and `TTS_ALMOST_EMPTY`.
- The main data structure is `struct synth_settings`, which captures ROM version, serial number, punctuation/formant/pitch/speed/volume settings, dictionary flags, available RAM, articulation, reverb, and whether indexing is implemented.

## Control Flow
- The header itself has no runtime flow; consumers use its constants to interpret port status and its structure layout to parse interrogation responses from DoubleTalk-family devices.
- That means a large amount of driver branching in `speakup_dtlk.c` and `speakup_ltlk.c` is effectively controlled by the declarations in this file.

## Dependencies
- It is mostly standalone, depending only on basic kernel type definitions available in the surrounding include context.
- Correctness depends on the hardware response format and bit assignments matching the structure and status masks encoded here.

## Integration Points
- The header is the shared vocabulary for DoubleTalk-family synth drivers, letting them log and reason about firmware settings without duplicating protocol layouts.
- Its `has_indexing` field is particularly relevant to Speakup's read-all machinery, which relies on synth-side index support where available.

## Risks
- All risks come from protocol drift or parse mismatches: if the response layout changes, interrogation code can silently misattribute fields while still compiling.
- The bit-mask constants are also easy to misuse because several status conditions have similar semantics but different timing behavior.

## Test/Build Signals
- Build confidence is simply that the drivers compile and the structure fields line up with their uses.
- Runtime confidence comes from meaningful interrogation logs and correct writable/full detection in the DoubleTalk-family drivers.

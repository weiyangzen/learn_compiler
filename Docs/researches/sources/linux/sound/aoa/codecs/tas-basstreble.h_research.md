# Research: sources/linux/sound/aoa/codecs/tas-basstreble.h

## Purpose
Provides TAS3004 bass and treble lookup helpers for user-facing tone controls.

## Important APIs/Data Structures
`tas3004_treble_table`, `tas3004_treble()`, `tas3004_bass_diff_to_treble`, and `tas3004_bass()` map ALSA control indices into hardware coefficients.

## Control Flow
Inline helpers clamp/translate indices by table lookup and offset relationships, returning one-byte coefficient values for TAS register programming.

## Dependencies
Depends on fixed-width integer types and inclusion by `tas.c`.

## Integration Points
`tas.c` uses these helpers when applying bass and treble ALSA control changes to TAS registers.

## Risks
Lookup table values encode hardware tuning; off-by-one changes alter audible EQ behavior. The bass helper depends on the treble table relationship.

## Test/Build Signals
Build signal is inclusion by TAS codec. Runtime signal is bass/treble controls producing expected register values over their full ranges.

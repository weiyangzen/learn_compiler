# Research: sources/linux/sound/isa/gus/gus_tables.h

## Purpose

`gus_tables.h` declares or defines lookup tables used by GF1 volume and synthesis calculations. In this subset only the attenuation table is actively compiled, while a scale table is preserved in disabled code.

## Important APIs/Data Structures

- `SNDRV_GF1_SCALE_TABLE_SIZE` and `SNDRV_GF1_ATTEN_TABLE_SIZE` define table lengths.
- When `__GUS_TABLES_ALLOC__` is defined, `snd_gf1_atten_table[128]` is defined with attenuation values.
- Without `__GUS_TABLES_ALLOC__`, the header declares external table symbols.
- The disabled `snd_gf1_scale_table` block documents an older frequency/scale table shape.

## Control Flow

The header has compile-time behavior only. `gus_volume.c` defines `__GUS_TABLES_ALLOC__` before including it, causing storage for `snd_gf1_atten_table` to be emitted. Other users include the header without that macro to reference the external table.

## Dependencies

- Depends on the including C file to choose allocation versus declaration mode.
- The exported attenuation table is used by external synth code through the symbol export in `gus_volume.c`.
- Values are hardware-specific and not derived at runtime.

## Integration Points

- Included by `gus_volume.c` for table definition and export.
- Included by `gus_pcm.c`, which relies on GF1 volume conversion context.
- External `snd-gus-synth` users can reference `snd_gf1_atten_table`.

## Risks

- Defining `__GUS_TABLES_ALLOC__` in more than one translation unit would create duplicate definitions.
- Changing table values changes audible volume/envelope behavior for synth users.
- The disabled scale table can be mistaken for active data; edits should distinguish compiled versus archived code.

## Test/Build Signals

- Build should produce exactly one definition of `snd_gf1_atten_table`.
- Module symbol checks should show the attenuation table exported by `gus_volume.c`.
- Audio/synth regression tests should compare attenuation behavior after table edits.

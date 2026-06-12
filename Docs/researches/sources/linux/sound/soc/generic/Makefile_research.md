# Research: sources/linux/sound/soc/generic/Makefile

## Purpose
`Makefile` maps generic ASoC Kconfig symbols to their compiled object files. It builds simple-card utilities, simple-card, audio graph card, audio graph card2, graph-card2 custom sample, and test component modules/objects.

## Important APIs/Data Structures
- Composite object definitions map module names to source objects, for example `snd-soc-audio-graph-card-y := audio-graph-card.o`.
- `obj-$(CONFIG_SND_...)` lines include each composite object when the corresponding Kconfig symbol is enabled.

## Control Flow
There is no runtime control flow. Kbuild expands enabled `obj-*` entries and links the listed `*-y` objects into built-in or module artifacts.

## Dependencies
- Depends on symbols defined in the sibling `Kconfig`.
- Source files named here must exist and export any symbols expected by other drivers.

## Integration Points
- Connects generic ASoC configuration to actual driver compilation.
- The `snd-soc-audio-graph-card.o` artifact contains `audio-graph-card.c`, including the exported `audio_graph_parse_of()`.

## Risks
- Object-name mismatches cause build failures or missing modules.
- Helper ordering matters when modules depend on symbols from `snd-soc-simple-card-utils`.

## Test/Build Signals
- Build each related `CONFIG_SND_*` option as `y` and `m` to verify object generation.
- `modinfo` or built-in link output should show the expected `snd-soc-*` artifacts.

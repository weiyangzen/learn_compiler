# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/headc57d.c

## Purpose
`headc57d.c` extends the C37D head implementation for NVC57D hardware. It adds display ID programming, updated output resource fields, updated output LUT surface/control programming, and C57D-specific mode/procamp behavior.

## Important APIs/data structures
It exports `headc57d_olut()` and publishes `const struct nv50_head_func headc57d`. Private callbacks include display ID, OR, procamp, output LUT set/clear/load variants, and mode programming. It reuses C37D view, cursor, dither, and static window mapping callbacks.

## Control flow
`headc57d_olut()` accepts identity, 256-entry, or 1024-entry output LUT states and chooses a loader. The 256-entry loader expands entries by interpolating four samples per entry after a VSS header, while the 1024/identity loader writes direct 16-bit RGB entries after the header. Mode programming writes raster fields, raw interlace fields, pixel clock, max clock, and head usage bounds.

## Dependencies
It depends on `head.h`, `atom.h`, `core.h`, `pushc37b`, and `clc57d` definitions. It reuses `head907d_ilut_check()` and several C37D callbacks.

## Integration points
`disp.c` uses `display_id()` through SST and MST output enable/disable paths. `head.c` relies on `olut_identity = true` to allow identity output LUT programming when no gamma blob is present.

## Risks
Display ID state must be cleared during output disable or MST cleanup. Output LUT memory layout includes a VSS header and a replicated terminal entry; incorrect size assumptions can corrupt LUT contents. Procamp is marked TODO and does not consume saturation/hue fields like older implementations.

## Test/build signals
Build validates NVC57D method names. Runtime signals include display ID updates on DP outputs, identity/256/1024 gamma behavior, successful modesets with static window mapping, and no LUT address/control mismatches.

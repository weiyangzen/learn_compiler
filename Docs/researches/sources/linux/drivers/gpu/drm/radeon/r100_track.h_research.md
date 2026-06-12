# Research: sources/linux/drivers/gpu/drm/radeon/r100_track.h

## Purpose

`r100_track.h` defines the command-submission state tracker used by R100/R200/R300-era Radeon packet parsers. The structures record bound render targets, depth/AA buffers, vertex arrays, texture objects, cube-map faces, draw parameters, and dirty flags so parser code can validate that draw packets cannot address memory beyond relocated buffer objects.

## Important APIs/Data Structures

- Texture and buffer limits are encoded by `R100_TRACK_MAX_TEXTURE`, `R200_TRACK_MAX_TEXTURE`, `R300_TRACK_MAX_TEXTURE`, `R100_MAX_CB`, and `R300_MAX_CB`.
- `struct r100_cs_track_cb` tracks one color/depth/AA-style buffer object, pitch, bytes per pixel, and offset.
- `struct r100_cs_track_array` tracks one vertex-array buffer and element size.
- `struct r100_cs_cube_info` records a cube-map face object, offset, width, and height.
- `struct r100_cs_track_texture` tracks one texture unit, including primary object, cube faces, pitch, dimensions, mip levels, bytes per pixel, coordinate type, depth, NPOT flags, enabled state, lookup-disable state, and DXT compression mode.
- `struct r100_cs_track` is the top-level state object containing render targets, z/AA buffers, vertex and draw controls, texture units, masks, and dirty flags.
- Declared parser/validator APIs include `r100_cs_track_check()`, `r100_cs_track_clear()`, `r100_cs_packet_parse_vline()`, `r200_packet0_check()`, `r100_reloc_pitch_offset()`, and `r100_packet3_load_vbpntr()`.

## Control Flow

The header has no executable logic. Runtime flow is provided by `r100.c` and R200 parser code: a parser allocates `struct r100_cs_track`, initializes it with `r100_cs_track_clear()`, updates fields while decoding packet0 and packet3 register writes, and calls `r100_cs_track_check()` before draw packets. Dirty flags limit validation to state that changed since the last check.

## Dependencies

- The header includes `radeon.h` for `struct radeon_bo`, `struct radeon_device`, `struct radeon_cs_parser`, and `struct radeon_cs_packet` declarations.
- It is tightly coupled to register decoding in `r100.c` and R200-specific packet checking elsewhere.
- The buffer-size checks depend on Radeon BO size APIs and relocation handling implemented outside this header.

## Integration Points

- `r100_cs_parse()` stores an instance in `p->track` and updates it from register writes such as color/depth offsets, pitches, texture formats, texture offsets, vertex formats, and draw controls.
- Relocation helpers populate `robj` pointers and rewritten IB addresses, then the tracking state uses those objects for bounds checks.
- Draw packet validation uses this state to validate color buffer, z buffer, AA resolve, vertex array, immediate vertex, indexed vertex, texture, and cube-map accesses.
- The declarations allow R200 packet checking code to share the same tracking and relocation helpers.

## Risks

- The structure defaults must be conservative. If `r100_cs_track_clear()` initializes any field too permissively, a later draw may pass validation without all required state.
- Texture-size accounting is subtle because it depends on mip levels, NPOT pitch mode, cube-map layout, 3D texture depth, compression format, and family-specific texture-unit counts.
- Dirty flags are performance-oriented; a missed dirty update in parser code can skip necessary revalidation.
- The arrays are fixed-size for the largest supported family, while active counts vary by ASIC. Parser code must respect `num_cb` and `num_texture`.

## Test/Build Signals

- Build signal: both R100 and R200 parser code should compile against these declarations and structure fields.
- Runtime signal: valid legacy OpenGL command streams with textures, cube maps, indexed draws, immediate draws, and render targets should pass parsing and execute.
- Failure signal: parser `-EINVAL` for valid workloads, warnings about missing buffers, or buffer-too-small diagnostics point to tracking-state mismatch; successful malicious or malformed IBs would indicate a validation bug.

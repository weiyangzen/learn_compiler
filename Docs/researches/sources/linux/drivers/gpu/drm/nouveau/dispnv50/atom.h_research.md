# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/atom.h

## Purpose
This header defines NV50 display atomic state extensions for global commits, heads/CRTCs, and windows/planes. It is the central data model that carries prepared modeset, plane, LUT, CRC, cursor, scaling, color, semaphore, and notifier programming into generation-specific method emitters.

## Important APIs/Data Structures
- `struct nv50_atom` extends `drm_atomic_state` with output lists and commit flags such as `lock_core` and `flush_disable`.
- `struct nv50_head_atom` extends CRTC state with window ownership, view/mode timings, output LUT, core surface, cursor, base/overlay metadata, dither, procamp, output resource flags, CRC state, and DP MST data.
- `struct nv50_wndw_atom` extends plane state with notifier, semaphore, input LUT, CSC, image, scale, point, and blend programming.
- Helper accessors include `nv50_head_atom_get()`, `nv50_head_atom_get_new()`, and `nv50_head_atom_get_encoder()`.

## Control Flow
Atomic check code populates these structures and marks `set`/`clr` masks. Commit code later inspects those masks and passes the prepared data to head, window, cursor, base, output, and CRC method emitters. The helper accessors retrieve typed state from generic DRM atomic state.

## Dependencies
It depends on DRM atomic types, nouveau encoder declarations, and CRC state definitions from `crc.h`. Many fields are consumed by the NV50 files in this work item, especially base, core, cursor, DAC, and CRC implementations.

## Integration Points
`base507c` and descendants consume `nv50_wndw_atom.image`, `xlut`, `csc`, `sema`, and `ntfy`. Cursor code consumes `image` and `point`. Core and output code consume `nv50_head_atom` mode/or/crc/interlock data. CRC atomic helpers store desired source in `nv50_crc_atom`.

## Risks
Many fields use narrow bitfields, so overflow or truncation during atomic preparation can become hardware programming bugs. Set/clear mask consistency is critical: missed mask bits mean state is prepared but not emitted, while stale bits can program invalid state.

## Test/Build Signals
Build coverage validates struct definitions across all display units. Runtime signals include successful atomic commits involving primary planes, cursors, output routing, LUT/CSC, CRC, and MST without state mismatch or missing update flags.

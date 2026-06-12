# Research: sources/linux/drivers/staging/media/atomisp/pci/base/circbuf/interface/ia_css_circbuf_desc.h

## Purpose
Implements inline operations on circular-buffer descriptors without requiring access to the element array.

## Important APIs/Data Structures
Works on `ia_css_circbuf_desc_t`. APIs test empty/full, initialize size, compute positions and offsets, count used elements, and count free elements.

## Control Flow
All operations are inline. Full detection tests whether `end + 1 mod size == start`; empty tests `end == start`; position and offset calculations normalize negative/wrapped movement.

## Dependencies
Uses `type_support.h`, `math_support.h`, `platform_support.h`, `sp.h`, and `ia_css_circbuf_comm.h`.

## Integration Points
Used directly by `ia_css_circbuf.h` and likely by lower-level queue users that only need descriptor state.

## Risks
`ia_css_circbuf_desc_init()` only sets `size`; callers must ensure `start`, `end`, and `step` are initialized elsewhere. `get_free_elems()` returns `size - used`, while full semantics reserve a padding slot, so callers need consistent interpretation.

## Test/Build Signals
Compile validates inline references. Boundary tests should cover `size == 0` assertion paths, wraparound offsets, and full/empty distinction.

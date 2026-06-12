# Research: sources/linux/drivers/gpu/drm/drm_displayid_internal.h

## Purpose
`drm_displayid_internal.h` defines the private constants, packed wire structures, iterator state, and helper prototypes used to parse DisplayID data inside DRM EDID handling.

## Important APIs/Data Structures
- Constants cover DisplayID 1.x and 2.0 data block tags, product/primary-use values, VESA OUI, and MSO bit fields.
- Packed structures model DisplayID headers, generic blocks, tiled topology blocks, type 1 detailed timings, type 9 formula timings, and VESA vendor-specific blocks.
- `struct displayid_iter` stores the EDID pointer, current section pointer, length, index, extension index, cached version/primary-use, and quirk bits.
- `displayid_iter_for_each(block, iter)` wraps `__displayid_iter_next()`.

## Control Flow
This header does not implement parsing, but it defines the state machine fields used by `drm_displayid.c`: section discovery through `ext_index`, intra-section traversal through `idx`, and metadata persistence through `version` and `primary_use`.

## Dependencies
It includes Linux bit and type definitions and forward-declares `struct drm_edid`. The packed layouts are consumed by DisplayID parsing implementation and downstream EDID mode/tile parsers.

## Integration Points
Other DRM EDID code can include this internal header to walk DisplayID blocks and decode known payloads. The structures are intentionally private and should not become UAPI because they reflect raw on-wire data and parser internals.

## Risks
All payload structures are packed and map untrusted display-provided bytes. Any consumer must verify block tag, revision, and `num_bytes` before reading flexible-array payloads. Version 1.x and 2.0 tags overlap semantically but use different numeric ranges, so parsers must respect `displayid_version()`.

## Test/Build Signals
Compile signals include packed-structure availability and macro names matching implementation code. Parser tests should validate tag constants, timing structure sizes, tiled topology decoding, and iterator macro behavior.

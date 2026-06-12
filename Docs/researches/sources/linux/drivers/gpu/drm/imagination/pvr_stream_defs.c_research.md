# Research: sources/linux/drivers/gpu/drm/imagination/pvr_stream_defs.c

## Purpose
This file provides the concrete stream descriptors for all supported PowerVR firmware command types, mapping ordered UAPI stream fields into `rogue_fwif_*` firmware structures with feature and quirk predicates.

## Important APIs/Data Structures
- Exported descriptors: `pvr_cmd_geom_stream`, `pvr_cmd_frag_stream`, `pvr_cmd_compute_stream`, `pvr_cmd_transfer_stream`, `pvr_static_render_context_state_stream`, and `pvr_static_compute_context_state_stream`.
- Descriptor macros `PVR_STREAM_DEF*` generate `struct pvr_stream_def` entries with offsets, sizes, array sizes, and feature conditions.
- Extension streams cover quirks BRN47217 and BRN49927 for geometry, fragment, and compute command payloads.

## Control Flow
There is no runtime logic beyond descriptor initialization. `pvr_stream_process()` walks these arrays in order, copying supported fields and optional extension payloads into firmware structures.

## Dependencies
- Firmware interface structures from `pvr_rogue_fwif_client.h` and `pvr_rogue_fwif_stream.h`.
- Feature identifiers from `pvr_device_info.h`.
- UAPI command definitions from `pvr_drm.h`.
- `pvr_stream.h` for descriptor types.

## Integration Points
- Job submission and context setup code use the exported descriptors declared in `pvr_stream_defs.h`.
- Feature-conditioned entries let one userspace stream format support multiple Rogue hardware variants.
- Extension headers synchronize UAPI quirk payloads with firmware command members.

## Risks
- The file comments explicitly require new parameters to be appended to preserve stream order.
- Mis-sized array or scalar descriptors can corrupt firmware command payloads.
- Quirk valid masks and header masks must match `pvr_stream_create_musthave_masks()` or valid streams may be rejected, and required workarounds may be omitted.

## Test/Build Signals
- Build verifies all destination members exist through `offsetof()`.
- Runtime decode failures appear as `-EINVAL` from `pvr_stream_process()`.
- No dedicated tests are present in the listed files.

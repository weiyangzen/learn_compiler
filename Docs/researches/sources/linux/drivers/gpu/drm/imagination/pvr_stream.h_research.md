# Research: sources/linux/drivers/gpu/drm/imagination/pvr_stream.h

## Purpose
This header declares the generic PowerVR command-stream decoding model used to translate compact UAPI streams into firmware command structures.

## Important APIs/Data Structures
- `enum pvr_stream_type`: geometry, fragment, compute, transfer, static render context, and static compute context streams.
- `enum pvr_stream_size`: scalar widths and array copy mode.
- `PVR_FEATURE_NOT` and `PVR_FEATURE_NONE` encode feature predicates in stream definitions.
- `struct pvr_stream_def`: destination offset, field size, array size, and feature condition.
- `struct pvr_stream_ext_def` and `struct pvr_stream_ext_header`: quirk extension stream descriptors.
- `struct pvr_stream_cmd_defs`: complete descriptor for one command type.
- `pvr_stream_process()` and `pvr_stream_create_musthave_masks()` are the public APIs.

## Control Flow
The header defines data consumed by `pvr_stream.c`; callers select a command definition and pass raw stream bytes plus destination storage into `pvr_stream_process()`.

## Dependencies
- Linux bit, limits, and type headers.
- Forward declarations for `struct pvr_device` and `struct pvr_job`.

## Integration Points
- `pvr_stream_defs.c` provides concrete `pvr_stream_cmd_defs` instances.
- Job creation paths select definitions from `pvr_stream_defs.h` and pass device context for feature/quirk filtering.
- Firmware interface structures define the destination offsets used in descriptors.

## Risks
- The descriptor model depends on `offsetof()`-generated offsets matching firmware structs and UAPI stream order.
- Feature negation uses the high bit of a `u32`; feature identifiers must not collide with `PVR_FEATURE_NOT`.
- Array descriptors carry byte sizes, so incorrect array definitions can over-copy within destination objects.

## Test/Build Signals
- Compilation verifies public prototypes and enum/struct availability.
- Stream decode behavior is indirectly tested through job submission paths; no local unit tests are listed.

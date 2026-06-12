# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_stream.h

## Purpose

`dc_stream.h` declares the public stream state, update structures, and stream operations for AMD display core. A stream represents a scanout timing, sink, link signal, color/output state, metadata, cursor behavior, writeback state, CRC configuration, and dynamic refresh controls.

## Important APIs/Data Structures

- `struct dc_stream_state` is the central stream object, containing sink/link identity, timing, source/destination rectangles, output color state, DSC/metadata/writeback state, status, debug options, MALL/SubVP fields, and reference data.
- `struct dc_stream_status` records stream-to-plane associations and timing sync information.
- Update structures include `union stream_update_flags`, `struct dc_stream_update`, `struct dc_writeback_update`, and `struct dc_mst_stream_bw_update`.
- Commit/update APIs include `dc_update_planes_and_stream()`, staged init/prepare/execute/cleanup helpers, and `dc_commit_updates_for_stream()`.
- Lifecycle APIs include create/copy/update signal, retain/release, status accessors, and current stream enumeration.
- Runtime operations include DP SDP send, scanout position, writeback add/remove, DSC resource addition, dynamic metadata, validation, stereo, sync trigger, cursor programming, DRR/vmin-vmax, CRC, static-screen parameters, dither/dynamic expansion, gamut remap, CSC matrix, and 3D LUT helpers.

## Control Flow

The stream lifecycle starts with sink-based creation, configuration of timing and rectangles, validation, state insertion, and commit. Runtime updates can go through the all-in-one update path or staged scratch-space prepare/execute/cleanup flow. Cursor, CRC, metadata, writeback, and color changes use targeted functions that mutate or program stream-associated hardware after validation as appropriate.

## Dependencies

The header includes `dc_types.h`, `dc_hw_types.h`, and other display-core definitions indirectly through those headers. It depends on stream/plane/sink/link/status/resource types, writeback and color-management structures, and `enum dc_status`.

## Integration Points

This is one of the primary public DC contracts consumed by display-manager/KMS integration, atomic commit code, link encoders, color management, cursor paths, writeback, VRR/DRR control, CRC testing, and stream validation.

## Risks

- `dc_stream_state` is large and high-blast-radius; field additions require copy, compare, and release paths to stay synchronized.
- Update flags must accurately reflect changed fields, or commits may skip required hardware programming.
- Many APIs accept mutable pointers and assume valid state/link/sink associations.
- Runtime programming functions can race with commit transitions if caller locking is wrong.

## Test/Build Signals

Build coverage is broad across DC stream, resource, and display-manager code. Runtime signals include stream create/copy/release stress, atomic modesets, plane+stream updates, cursor movement, dynamic HDR metadata, writeback, DSC validation, VRR/DRR changes, CRC reads, and color pipeline updates.

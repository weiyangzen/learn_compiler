# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_display_cfg_types.h

## Purpose

This header defines the public DML2.1 display configuration model. It captures planes, streams, surfaces, scaling/composition, timing, link output, writeback, cursor, TDLUT, VM, MALL/SubVP, power-management, and hardware override inputs used by the mode support and mode programming pipeline.

## Important APIs/data structures

- Capacity constants: `DML2_MAX_PLANES`, `DML2_MAX_DCN_PIPES`, `DML2_MAX_MCACHES`, and `DML2_MAX_WRITEBACK` bound fixed-size arrays throughout top-level and core data structures.
- Format and mode enums describe swizzle, source pixel format, chroma sample positioning, rotation, output format/encoder/rate, p-state type, UCLK p-state strategy, SVP override, refresh-from-MALL override, ODM mode, scaling transform, DSC enable policy, TDLUT addressing/width, and Twait budgeting policy.
- `struct dml2_surface_cfg` describes physical surface size/pitch for plane0 and plane1 plus DCC enablement and informative DCC rates.
- `struct dml2_composition_cfg` describes rotation, mirroring, viewport rectangles, scaler enablement, scaling ratios/taps, and output rectangle width.
- `struct dml2_timing_cfg` describes stream timing, DSC request state, interlace, DRR state, and nominal vblank.
- `struct dml2_link_output_cfg` describes output format and link characteristics, including disabled/phantom output and validation control.
- `struct dml2_plane_parameters` combines surface, composition, stream binding, metadata, cursor, TDLUT, immediate flip, and per-plane overrides.
- `struct dml2_stream_parameters` combines timing, output, writeback, ODM/SubVP/dynamic ODM overrides, minimum vblank idle requirements, and Twait budgeting overrides.
- `struct dml2_display_cfg` is the central input object: global VM flags, page table limits, plane/stream arrays, counts, hardware overrides, power-management disables, synchronization policy, SubVP implicit PMO enablement, and blanking state.
- `struct dml2_pipe_configuration_descriptor` and `struct dml2_plane_mcache_configuration_descriptor` describe per-pipe viewport slices and MCache allocation references for MCache register programming.

## Control flow

This file has no executable code, but it defines the configuration graph traversed by the DCN4 core. In `dml2_core_dcn4.c`, the core expands a `dml2_display_cfg` when implicit SubVP PMO is enabled by cloning stream and plane descriptors into phantom entries, mutating phantom timings and plane overrides, and tracking main-to-phantom indices in scratch space. Mode support and mode programming then iterate `num_planes` and `num_streams`, use per-plane `stream_index` to associate planes with streams, and use overrides such as `legacy_svp_config`, `refresh_from_mall`, immediate flip, and timing information to derive support and register programming.

## Dependencies

The header includes `dml2_external_lib_deps.h` for basic C types. It is included by `dml_top_types.h`, which connects these input descriptors to programming outputs and top-level operation structs. Several enum values are interpreted by `dml2_core_dcn4.c`, especially ODM modes, p-state support types, SubVP override modes, and refresh-from-MALL override modes.

## Integration points

- `dml_top_types.h` embeds `dml2_display_cfg` in check/build operation structs and in `dml2_display_cfg_programming`.
- `dml2_core_dcn4.c` consumes `dml2_display_cfg` for mode support, mode programming, implicit SubVP expansion, and MCache allocation.
- DCHUB programming depends on the surface, composition, timing, cursor, DCC, VM, and override fields to compute pipe registers and watermarks.
- MCache programming uses `dml2_plane_mcache_configuration_descriptor` to connect a plane descriptor, allocation, and pipe viewport splits.

## Risks

- The fixed maximum counts are widely assumed by static arrays. Any path that increments `num_planes` or `num_streams`, especially implicit phantom creation, must stay within `DML2_MAX_PLANES`.
- Many override fields are debug or simulation hooks; enabling them in production paths can bypass normal support checks or force unsafe hardware programming.
- `stream_index` is the key relationship between planes and streams and is not type-safe. Invalid or stale indices can corrupt unrelated per-stream results.
- Plane0/plane1 meanings vary by pixel format. Code that treats plane1 as chroma without checking format can mis-handle RGB-alpha, mono, or packed formats.
- DRR and SubVP state is split across timing, stream overrides, plane overrides, and global overrides, so partial updates can create inconsistent configurations.

## Test/build signals

- Build signal: files including `dml_top_types.h` should see these enums and structures without circular dependency errors.
- Mode-support signal: representative configurations should report correct support for RGB, YUV planar, DCC, cursor, writeback, DSC, ODM combine/split, DRR, and SubVP overrides.
- Programming signal: generated `dml2_display_cfg_programming.display_config` should preserve input descriptors for non-implicit paths and should expose phantom descriptors only through phantom programming fields for implicit SubVP paths.
- Boundary signal: tests should cover zero, one, and maximum plane/stream counts, plus implicit SubVP expansion near array limits.

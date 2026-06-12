# Research: sources/linux/drivers/gpu/drm/i915/display/skl_universal_plane.h

## Purpose

This header declares the public interface for Skylake-and-newer universal plane support. It exposes plane creation, initial framebuffer readout/fixup, hardware format conversion, surface offset calculation, ICL+ NV12 plane linking/classification, HDR plane classification, and AUX-distance computation.

## Important APIs/Data Structures

- `skl_universal_plane_create(struct intel_display *display, enum pipe pipe, enum plane_id plane_id)` returns a newly allocated and registered `struct intel_plane`.
- `skl_get_initial_plane_config()` and `skl_fixup_initial_plane_config()` serve boot/handoff readout of the primary plane.
- `skl_format_to_fourcc()` converts hardware `PLANE_CTL_FORMAT_*` encodings into DRM FourCC values.
- `skl_calc_main_surface_offset()` computes an aligned main surface offset plus x/y coordinates from `struct intel_plane_state`.
- `icl_link_nv12_planes()` links the UV plane state and Y plane state for ICL+ semiplanar scanout.
- `icl_is_nv12_y_plane()`, `icl_hdr_plane_mask()`, and `icl_is_hdr_plane()` classify plane IDs.
- `skl_plane_aux_dist()` computes the register value distance from main to AUX surface for a color plane.
- The header forward-declares `struct intel_crtc`, `struct intel_display`, `struct intel_initial_plane_config`, `struct intel_plane_state`, `struct skl_ddb_entry`, and `struct skl_wm_level` to keep includes light.

## Control Flow

The header itself has no runtime control flow. It defines the module boundary used by display initialization, initial modeset readout, watermark programming, and other display helpers that need plane classification or surface address helpers without depending on the full implementation file.

## Dependencies

It includes only `<linux/types.h>` and relies on forward declarations for all i915 display structures and `enum pipe`/`enum plane_id`. The actual implementations are in `skl_universal_plane.c`, with register definitions in `skl_universal_plane_regs.h`.

## Integration Points

- Display initialization calls `skl_universal_plane_create()` to populate per-pipe DRM planes.
- Initial modeset readout calls the initial config helpers to preserve firmware-programmed primary planes.
- Watermark and plane programming code can use `skl_plane_aux_dist()` and `skl_calc_main_surface_offset()` to align state with register encoding.
- ICL+ NV12 handling uses the Y-plane/HDR classification helpers when pairing planes and selecting format tables.

## Risks

- This header exposes helpers that are tightly coupled to hardware register semantics. Callers must pass already validated `intel_plane_state` and matching display generation assumptions.
- The forward declarations keep dependencies low but make type mismatches visible only at compile time in users including the full definitions elsewhere.
- `icl_hdr_plane_mask()` is declared here and implemented in the C file; future changes to plane masks must keep both HDR and NV12 Y-plane logic consistent.

## Test/Build Signals

- Build signal is successful compilation of users that include this header without needing extra includes.
- Runtime validation comes through the implementation: plane creation, initial FB readout, NV12 linking, and AUX-distance programming.
- No build or test command was run for this documentation-only research item.

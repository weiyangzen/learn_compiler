# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_topology.h

## Purpose

This header declares the GT topology API used by Xe DRM code to initialize, dump, iterate, and query fused hardware units. It is the public interface for consumers that need to know which DSS, EU, and L3 resources are available on a `struct xe_gt`.

## Important APIs/Data Structures

- `for_each_dss(dss, gt)` iterates every DSS bit present in either the geometry or compute DSS masks.
- `xe_gt_topology_init()` loads the fuse topology into `gt->fuse_topo`.
- `xe_gt_topology_dump()` prints the current topology into a `drm_printer`.
- `xe_gt_topology_mask_last_dss()` returns the last set DSS bit or `XE_MAX_DSS_FUSE_BITS` when the input mask is empty.
- `xe_dss_mask_group_ffs()` and `xe_l3_bank_mask_ffs()` expose first-set-bit helpers for grouped DSS and L3 masks.
- `xe_gt_topology_has_dss_in_quadrant()`, `xe_gt_has_geometry_dss()`, `xe_gt_has_compute_dss()`, `xe_gt_has_discontiguous_dss_groups()`, and `xe_gt_topology_report_l3()` expose higher-level topology predicates.

The header relies on `xe_gt_types.h` for `struct xe_gt` and bitmap typedefs such as `xe_dss_mask_t`.

## Control Flow

There is no runtime control flow beyond the inline `xe_gt_topology_mask_last_dss()` and the `for_each_dss` macro. The macro uses `for_each_or_bit()` to present a unified DSS view to callers, avoiding duplicate open-coded OR masks. The inline helper delegates directly to `find_last_bit()` using the fixed maximum DSS fuse-bit width.

## Dependencies

The header depends on Linux bitmap iteration facilities being available through included Xe headers. It forward-declares `struct drm_printer` so consumers can include this API without pulling in DRM printer definitions unless they call the dump implementation.

## Integration Points

This API is integrated by GT initialization code, engine/CCS discovery code, register steering code, debug output, and any query path that needs stable topology information. The `for_each_dss` macro is particularly important for callers that should treat geometry-only and compute-only DSS as present hardware.

## Risks

The macro exposes the fixed `XE_MAX_DSS_FUSE_BITS` width, so callers must not assume platform-specific smaller masks unless they separately use GT fuse-register counts. The last-bit helper returns the sentinel value from `find_last_bit()` on empty input, which must not be mistaken for a valid DSS index. L3 reporting is explicitly conditional and ABI-related, so consumers should call `xe_gt_topology_report_l3()` instead of printing or exporting L3 masks unconditionally.

## Test/Build Signals

Build validation is straightforward: consumers compile against the declarations and bitmap typedefs. Runtime validation comes indirectly from topology initialization and dump output in `xe_gt_topology.c`. There are no standalone tests in this header.

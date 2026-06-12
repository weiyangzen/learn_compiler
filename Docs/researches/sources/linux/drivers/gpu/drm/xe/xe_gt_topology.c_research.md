# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_topology.c

## Purpose

This file initializes and reports the GT fuse topology for the Xe DRM driver. It reads hardware fuse registers for geometry DSS, compute DSS, execution-unit availability, and L3 bank availability, normalizes platform-specific encodings into bitmap fields stored in `struct xe_gt::fuse_topo`, and exposes small topology query helpers used by engine setup and register steering.

## Important APIs/Data Structures

- `xe_gt_topology_init()` is the main initializer. It loads DSS masks, EU masks, L3 bank masks, then dumps the resulting topology to a GT debug printer.
- `xe_gt_topology_dump()` prints geometry DSS, compute DSS, EU mask/type, and conditionally the L3 bank mask.
- `xe_gt_topology_report_l3()` suppresses media-GT L3 reporting on Xe3 media and newer, where reported values are known unreliable and not useful for userspace except for older ABI compatibility.
- `xe_dss_mask_group_ffs()`, `xe_l3_bank_mask_ffs()`, `xe_gt_topology_has_dss_in_quadrant()`, `xe_gt_has_geometry_dss()`, `xe_gt_has_compute_dss()`, and `xe_gt_has_discontiguous_dss_groups()` are exported query helpers.
- The file writes into the bitmap typedefs `xe_dss_mask_t`, `xe_eu_mask_t`, and `xe_l3_bank_mask_t` defined in `xe_gt_types.h`.

## Control Flow

`xe_gt_topology_init()` selects arrays of geometry and compute fuse registers and asserts that GT platform info does not request more registers than those arrays provide. `load_dss_mask()` reads each requested register through `xe_mmio_read32()` and converts the dword array into a bitmap.

EU initialization reads `XELP_EU_ENABLE`. Pre-Xe_HP platforms invert bit meaning, so the code flips disabled-bit encodings into enabled-bit encodings. Newer SIMD16 platforms map one register bit to one EU; older SIMD8 platforms expand each set bit into two EU bits. The resulting mask and `enum xe_gt_eu_type` are stored together.

L3 initialization is the most platform-dependent path. `load_l3_bank_mask()` chooses register fields and replication patterns based on graphics version and platform. `gen_l3_mask_from_pattern()` is the common helper that repeats a per-node/per-mask-bit bitmap pattern across enabled memory-L3 nodes. The fallback path uses an inverted 1:1 mask from `MIRROR_FUSE3`.

The query helpers combine bitmaps and simple bit searches. `xe_gt_topology_has_dss_in_quadrant()` ORs geometry and compute DSS masks, divides the active fuse-register span into four quadrants, and checks whether any DSS exists in the requested quadrant. `xe_gt_has_discontiguous_dss_groups()` walks DSS steering groups and flags gaps.

## Dependencies

The file depends on Xe MMIO accessors, GT/platform version macros, register definitions in `regs/xe_gt_regs.h`, MCR steering iteration, workaround state via `XE_GT_WA`, and Linux bitmap helpers such as `bitmap_from_arr32`, `bitmap_or`, `bitmap_shift_left`, and `find_*_bit`.

## Integration Points

The populated `gt->fuse_topo` fields feed engine availability, CCS quadrant decisions, register steering, debug output, and likely userspace topology reporting through query paths elsewhere. L3 reporting behavior is ABI-sensitive for media GTs.

## Risks

Incorrect platform/version branching can expose wrong topology to engine setup or userspace. L3 masks have several compact hardware encodings, so pattern size or node-mask mistakes can silently mis-map banks. The register-count asserts protect array bounds but depend on earlier GT info being initialized correctly. EU mask expansion must preserve legacy inverted semantics.

## Test/Build Signals

Build coverage comes from compiling the Xe DRM driver with this file and register macros enabled. Runtime signals are the topology dump lines showing DSS masks, EU mask/type, and L3 mask where applicable. Kunit coverage is not included in this file; practical validation requires platform boot logs and comparing masks against known fuse/register values.

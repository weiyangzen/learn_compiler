# Research: sources/linux/drivers/gpu/drm/i915/intel_gvt_mmio_table.c

## Purpose
This file defines the MMIO register ranges that GVT must snapshot or track for virtual GPU support. It exposes a table-iteration function that invokes a caller-provided callback for generic, generation-specific, and platform-specific register blocks.

## Important APIs/Data Structures
- `MMIO_F(reg, s)` and `MMIO_D(reg)` call the iterator callback with register offsets and sizes.
- `MMIO_RING_F()` and `MMIO_RING_D()` repeat ring register entries for render, blitter, video, and VEBOX engines, with optional second VCS.
- Iterators: `iterate_generic_mmio()`, `iterate_bdw_only_mmio()`, `iterate_bdw_plus_mmio()`, `iterate_pre_skl_mmio()`, `iterate_skl_plus_mmio()`, and `iterate_bxt_mmio()`.
- Public export: `intel_gvt_iterate_mmio_table()`.

## Control Flow
Iteration always starts with the generic register set. It then branches by platform: Broadwell adds BDW-only, BDW-plus, and pre-SKL ranges; Skylake/Kaby Lake/Coffee Lake/Comet Lake add BDW-plus and SKL-plus ranges; Broxton adds BDW-plus, SKL-plus, and BXT-specific PHY/display/GT ranges. Any callback error stops iteration and propagates upward.

## Dependencies
- Large register-definition surface from display, GT, GMD, pcode, PVINFO, MCHBAR, and GVT headers.
- Platform predicates and engine availability checks from i915 and GT code.
- `intel_gvt.h` supplies the iterator type and callback contract.
- Export namespace `I915_GVT` exposes the iterator to GVT modules.

## Integration Points
- `intel_gvt.c` uses this iterator to populate the initial MMIO snapshot.
- GVT register-tracking code can reuse the same table by providing a different callback.
- Display and GT register headers define the table entries, so register renames or moves must be reflected here.

## Risks
- The table is manually maintained; missing registers can break vGPU restore, emulation, or migration behavior.
- Some entries are raw offsets, which are harder to audit than named register macros.
- Callback sizes vary from 4-byte registers to large regions such as MCHBAR mirror, PVINFO, DMC, palettes, and PHY ranges; handlers must validate bounds.
- Platform branching must match the supported-device list in `intel_gvt.c`.

## Test/Build Signals
- Callback return propagation makes invalid entries visible to snapshot callers.
- `WARN_ON` in the caller-side MMIO handler catches unaligned offsets.
- Namespace export is compiled only with GVT support, tying build coverage to `CONFIG_DRM_I915_GVT`.

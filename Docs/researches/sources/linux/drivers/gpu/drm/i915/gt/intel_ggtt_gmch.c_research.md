# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ggtt_gmch.c

## Purpose
`intel_ggtt_gmch.c` provides the pre-gen6 GMCH-backed GGTT implementation that delegates page-table operations to the legacy `intel-gtt`/AGP layer.

## Important APIs/data structures
Public functions are `intel_ggtt_gmch_probe()`, `intel_ggtt_gmch_enable_hw()`, and `intel_ggtt_gmch_flush()`. Local callbacks implement `insert_page`, `insert_entries`, `read_entry`, `clear_range`, `cleanup`, and `invalidate` for `struct i915_address_space` and `struct i915_ggtt`.

## Control flow
Probe calls `intel_gmch_probe()`, queries total GGTT size, GMADR base, and mappable aperture through `intel_gmch_gtt_get()`, sets `ggtt->gmadr`, installs allocation and VMA callbacks, selects clear/scratch/read operations, and records an Ironlake VT-d idle-map workaround when needed. Enabling hardware calls `intel_gmch_enable_gtt()`. Runtime mapping operations translate byte offsets to page indices and call the corresponding `intel_gmch_gtt_*` helper. Invalidation flushes the GMCH GTT.

## Dependencies
The file depends on Linux AGP backend support, DRM printing, `drm/intel/intel-gtt.h`, PCI device access, i915 VT-d detection, generation/platform macros, and the shared `intel_gtt.h`/GT register definitions.

## Integration points
This is the legacy fallback selected by `intel_ggtt.c` for hardware older than gen6. It still uses the common GGTT VMA ops `intel_ggtt_bind_vma()` and `intel_ggtt_unbind_vma()` while routing the actual PTE updates through GMCH helpers.

## Risks
The return convention from `intel_gmch_probe()` is inverted relative to many kernel APIs, and the code treats false as failure. VT-d on mobile gen5 requires idling before IOMMU unmaps, which can degrade performance but avoids stale DMA. Cache flag selection is reduced to cached versus uncached AGP user memory.

## Test/build signals
Build coverage requires x86 AGP and intel-gtt symbols. Runtime signals include successful GMCH probe, aperture sizing, optional Ironlake quirk notices, GTT flushes, and correct legacy VMA binding on pre-gen6 systems.

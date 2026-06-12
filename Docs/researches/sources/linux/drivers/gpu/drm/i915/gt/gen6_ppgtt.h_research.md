# Research: sources/linux/drivers/gpu/drm/i915/gt/gen6_ppgtt.h

## Purpose
This header defines the Gen6 PPGTT object layout, indexing helpers, iteration macros, and public PPGTT control entry points.

## Important APIs/Data Structures
`struct gen6_ppgtt` embeds `struct i915_ppgtt base` and adds a flush mutex, GGTT VMA, MMIO page-directory address, `pp_dir`, atomic pin count, and `scan_for_unused_pt`. Inline helpers are `gen6_pte_index()`, `gen6_pte_count()`, `gen6_pde_index()`, and `to_gen6_ppgtt()`. Iteration macros are `gen6_for_each_pde()` and `gen6_for_all_pdes()`.

## Control Flow
The header has no executable runtime flow, but its iteration macros drive PDE walks in allocation, flushing, cleanup, and unbind code. The macros update start/length variables as they advance.

## Dependencies
It includes `intel_gtt.h` and relies on i915 page-table constants such as `GEN6_PDE_SHIFT`, `GEN6_PTES`, and `I915_PDES`.

## Integration Points
The declarations connect Gen6 PPGTT creation, pinning, unpinning, and hardware enablement to the wider GT and VM setup code. The conversion helper is used by VM callbacks to recover the concrete Gen6 object.

## Risks
The PDE iteration macro intentionally mutates most parameters; callers must pass simple variables without side effects. The `to_gen6_ppgtt()` helper assumes `base` remains at offset zero in `struct gen6_ppgtt`.

## Test/Build Signals
Build signals are successful users of the struct, macros, and prototypes. Runtime signals are indirect through PPGTT creation, binding, flushing, and cleanup paths in `gen6_ppgtt.c`.

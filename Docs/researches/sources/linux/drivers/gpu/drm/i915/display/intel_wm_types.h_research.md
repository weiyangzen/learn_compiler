# Research: sources/linux/drivers/gpu/drm/i915/display/intel_wm_types.h

## Purpose

`intel_wm_types.h` defines shared data structures for legacy and modern i915 display watermark state. It gives platform watermark backends a common vocabulary for FIFO watermark values, self-refresh watermarks, DDL values, DDB partitioning, and SKL display data buffer entries.

## Important APIs/Data Structures

- `enum intel_ddb_partitioning` identifies supported DDB partitioning modes.
- `struct ilk_wm_values` stores Ironlake-style pipe and low-power watermark register values plus FBC and partitioning state.
- `struct g4x_pipe_wm`, `struct g4x_sr_wm`, and `struct g4x_wm_values` represent G4X-style pipe, self-refresh, HPLL, CXSR, and FBC watermark state.
- `struct vlv_wm_ddl_values` and `struct vlv_wm_values` represent Valleyview/Cherryview pipe, DDL, level, and CXSR state.
- `struct skl_ddb_entry` stores SKL+ DDB start/end block ranges.
- Inline helpers `skl_ddb_entry_size()` and `skl_ddb_entry_equal()` provide basic DDB arithmetic/comparison.

## Control Flow

This header has no runtime flow. Consumers allocate/fill these structs during watermark computation, compare old and new entries, and program hardware from the computed values. The inline helpers are simple arithmetic and equality checks.

## Dependencies

The file depends on Linux integer types and `intel_display_limits.h` for `I915_MAX_PLANES`. It deliberately does not include platform watermark implementation headers.

## Integration Points

Legacy i9xx/ILK/G4X/VLV watermark backends and SKL+ DDB code use these structures to exchange computed state with CRTC/plane/display state and hardware programming routines. `skl_ddb_entry` is an integration point between global DDB allocation and per-plane watermark programming.

## Risks

`skl_ddb_entry_size()` assumes `end >= start`; invalid entries underflow because the fields are unsigned. Array sizes depend on `I915_MAX_PLANES` and fixed pipe counts, so platform code must not index beyond supported hardware. These structures are low-level state containers and do not include validity flags for every field.

## Test/Build Signals

Build coverage checks structure visibility and inline helper use. Runtime signals include correct DDB allocation sizes, stable watermark state comparisons, and no underruns across platforms using ILK, G4X, VLV/CHV, and SKL+ watermark paths.

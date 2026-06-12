# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ggtt_gmch.h

## Purpose
`intel_ggtt_gmch.h` declares the GMCH GGTT helper interface and provides non-x86 stubs.

## Important APIs/data structures
The header exposes `intel_ggtt_gmch_flush()`, `intel_ggtt_gmch_enable_hw()`, and `intel_ggtt_gmch_probe()` when `CONFIG_X86` is enabled. On non-x86 builds, flush is an empty inline and enable/probe return `-ENODEV`.

## Control flow
Generic GGTT code calls these helpers only for legacy paths. The preprocessor selects real declarations on x86 and safe stubs elsewhere, allowing the rest of the driver to compile without AGP/GMCH support.

## Dependencies
The header includes `intel_gtt.h`, which supplies the `drm_i915_private` and `i915_ggtt` context expected by the prototypes or inline stubs.

## Integration points
It is included by `intel_ggtt.c` for hardware enable/probe fallback and by the GMCH implementation itself.

## Risks
The main risk is platform gating: callers must tolerate `-ENODEV` on non-x86 and should not assume GMCH support exists. The real implementation also depends on legacy x86 AGP infrastructure.

## Test/build signals
Cross-architecture builds validate the stubs. x86 builds validate that the real functions are linked and that pre-gen6 GGTT probe/enable paths can call them.

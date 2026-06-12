# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_wa.c

## Purpose
`intel_display_wa.c` applies and queries display workarounds. It contains a small set of register-programming workarounds executed during display initialization and a central predicate function that tells callers whether a named workaround applies to the current platform, display version, PCH, or stepping.

## Important APIs/data structures
The exported APIs are `intel_display_wa_apply()` and `__intel_display_wa()`. Platform-specific apply helpers include `gen11_display_wa_apply()`, `xe_d_display_wa_apply()`, `adlp_display_wa_apply()`, and `xe3plpd_display_wa_apply()`. The static predicate `intel_display_needs_wa_16025573575()` recognizes display versions 30.00, 30.02, and 35.00.

The workaround enum itself is declared in `intel_display_wa.h`. Register programming uses `intel_de_rmw()` with register and bit definitions from `intel_display_regs.h`, including `GEN8_CHICKEN_DCPR_1`, `CLKREQ_POLICY`, `GEN9_CLKGATE_DIS_5`, and `GEN9_CLKGATE_DIS_0`.

## Control flow
`intel_display_wa_apply()` selects one platform branch: display version 35, Alder Lake-P, display version 12, or display version 11. The selected helper performs one or more register read-modify-write operations.

`__intel_display_wa()` switches on `enum intel_display_wa` and returns a boolean predicate for each workaround. Predicates use display version macros, platform booleans, stepping checks, and PCH type checks. The default case warns that a workaround enum lacks an implementation and returns false.

## Dependencies
The file depends on DRM warning/logging, display core/platform data, register definitions, display MMIO helpers, and stepping helpers. One predicate delegates to `intel_display_needs_wa_16023588340()`, which is inline-false for I915 builds in the header and external otherwise.

## Integration points
Initialization and resume paths call `intel_display_wa_apply()` to program global display workaround registers. Feature-specific code calls `intel_display_wa(display, WA_NAME)` through the header macro to conditionally alter behavior for documented hardware issues.

## Risks
Workaround predicates are hardware-contract code; wrong display version, stepping, or PCH ranges can enable a workaround on the wrong platform or miss a required one. The enum and switch must stay synchronized, and the default warning is the only local guard. Register writes in apply helpers have immediate hardware impact and must preserve unrelated bits via correct clear/set masks.

## Test/build signals
Build signals include switch coverage against enum additions and availability of all platform macros. Runtime signals include absence of missing-workaround warnings, expected register values after init/resume, and hardware issue reproduction tests on affected steppings. Cross-platform testing is important because many predicates are narrow generation or stepping gates.

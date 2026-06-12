# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_power.h

## Purpose

This header defines the public display power-domain model used by i915 display code. It declares the domain enum, power-domain masks and state containers, lifecycle APIs, refcount APIs, port/AUX mapping helpers, and RAII-style macros for scoped display power references.

## Important APIs/Data Structures

- `enum intel_display_power_domain` names every caller-visible power island, including display core, pipes, panel fitters, transcoders, DDI lanes/IO, AUX variants, audio, GMBUS, GT IRQ, DC-off, TC cold-off, and init domains.
- `struct intel_power_domain_mask` wraps a bitmap over `POWER_DOMAIN_NUM`.
- `struct i915_power_domains` stores global display power state, including lock, use counts, async put work, DC masks, and allocated power wells.
- `struct intel_display_power_domain_set` tracks a set of acquired domains, with per-domain wakerefs under runtime PM debug.
- APIs include initialization/cleanup, hardware lifecycle, suspend/resume, get/put, async put, set helpers, debug output, and DDI/AUX domain mapping.
- `with_intel_display_power()` and `with_intel_display_power_if_enabled()` provide scoped get/async-put loops.

## Control Flow

The header enforces domain ordering assumptions with comments and conversion macros: pipe, transcoder, and port domain instances must remain consecutive so arithmetic mapping works. Callers obtain one domain reference for the innermost hardware block they need, then release it synchronously or asynchronously. Set APIs let code acquire multiple domains and later release a mask or all domains from the set.

## Dependencies

The header depends on Linux mutex and workqueue types, bitmap macros, runtime PM ref-tracker declarations, and i915 display enum types such as `enum aux_ch` and `enum port`. It forward-declares most display structs to keep inclusion cost lower.

## Integration Points

Nearly all display hardware access flows through these APIs before touching registers. Connector, encoder, AUX, audio, power management, debugfs, and modeset code use the domain enum as a stable contract while `intel_display_power_map.c` maps those domains to platform-specific wells. Runtime PM debug builds integrate through tracked wakerefs stored per acquired domain.

## Risks

The enum ordering is part of the implementation contract; inserting new pipe, transcoder, port, or AUX values in the wrong place breaks arithmetic mapping helpers. Callers must pair every get with the correct put and must not use stale wakerefs. `INTEL_WAKEREF_DEF` hides tracking only in non-debug builds, so bugs may be visible only under debug runtime PM. The scoped macros use async puts by design, which can surprise code expecting immediate power-down.

## Test/Build Signals

Compile-time signal comes from all users matching the declared prototypes and enum values. Runtime signal comes from debugfs and runtime PM verification showing balanced `domain_use_count[]` and power-well refcounts. Port/AUX mapping users should be exercised on legacy DDI, Type-C, and Thunderbolt configurations because the enum arithmetic depends on consecutive ranges.

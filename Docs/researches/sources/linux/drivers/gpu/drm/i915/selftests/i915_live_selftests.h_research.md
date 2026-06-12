# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_live_selftests.h

## Purpose
Defines the ordered list of live i915 selftest suites using repeated `selftest(name, function)` macro entries. Live tests run after driver initialization against real hardware state.

## Important APIs/Data Structures
- `selftest(name, function)`: macro contract supplied by includers to generate enums, tables, or module parameters.
- Entries include suites such as `requests`, `vma`, `gtt`, `memory_region`, `perf`, `guc`, and `late_gt_pm`.

## Control Flow
The header has no standalone runtime flow. `i915_selftest.c` includes it multiple times with different `selftest` macro definitions to build enum identifiers, `struct selftest` arrays, and per-suite module parameters. Order matters: `sanitycheck` is first and `late_gt_pm` is intentionally last.

## Dependencies
Depends on the includer defining `selftest`; otherwise it defaults to an empty macro. Each listed function must be declared or visible to the compilation unit that expands the list.

## Integration Points
Feeds `live_selftests[]` and the live selftest module parameter set in `i915_selftest.c`. It is the registry that exposes live suites such as `i915_request_live_selftests()`, `i915_gem_gtt_live_selftests()`, and `intel_memory_region_live_selftests()`.

## Risks
Names must be unique C identifiers because they become enum constants and module parameter suffixes. Reordering can change runtime coverage and device state assumptions, especially for the first sanity check and last GT PM test. Removing entries disconnects suites from module-triggered live testing even if their implementation still builds.

## Test/Build Signals
Compile errors appear if a function name is missing or a generated enum/module parameter collides. Runtime selection is visible through `live_selftests` module parameters and `st_filter` matching in the common harness.

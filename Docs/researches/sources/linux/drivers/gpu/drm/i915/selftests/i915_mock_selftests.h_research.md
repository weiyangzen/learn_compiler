# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_mock_selftests.h

## Purpose
Defines the ordered list of mock i915 selftest suites that run before live driver use and rely on mock devices or software-only objects.

## Important APIs/Data Structures
- `selftest(name, function)`: expansion point used by `i915_selftest.c`.
- Entries include `fence`, `syncmap`, `requests`, `vma`, `gtt`, `hugepages`, and `memory_region`.

## Control Flow
There is no independent control flow. The common selftest harness includes the file repeatedly to generate enum values, dispatch tables, and module parameters. `sanitycheck` is kept first so the framework verifies itself before deeper mock suites run.

## Dependencies
Depends on includer-provided macro expansion and on each listed mock suite function being linked when selftests are enabled.

## Integration Points
Provides the registry for `mock_selftests[]` in `i915_selftest.c`, including this work group's `i915_sw_fence_mock_selftests()`, `i915_syncmap_mock_selftests()`, `i915_request_mock_selftests()`, `i915_vma_mock_selftests()`, `i915_gem_gtt_mock_selftests()`, and `intel_memory_region_mock_selftests()`.

## Risks
The names become generated identifiers and module parameters, so duplicate or non-identifier names break compilation. Since mock tests can run before normal load completes, entries must not require real hardware unless their implementation creates a safe mock substitute.

## Test/Build Signals
Build-time failures identify missing suite functions or macro expansion problems. Runtime harness output reports `DRIVER_NAME: Running <name>` for enabled mock entries.

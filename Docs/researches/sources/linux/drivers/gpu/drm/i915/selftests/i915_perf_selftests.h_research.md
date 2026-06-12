# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_perf_selftests.h

## Purpose
Defines the ordered list of performance-oriented selftest suites for the i915 harness.

## Important APIs/Data Structures
- `selftest(name, function)` registry entries: `engine_cs`, `request`, `migrate`, and `region`.
- Listed functions include `i915_request_perf_selftests()` and `intel_memory_region_perf_selftests()`.

## Control Flow
The file is macro data rather than executable code. `i915_selftest.c` includes it to generate perf suite enum values, `perf_selftests[]`, and module parameters.

## Dependencies
Depends on `i915_selftest.c` macro expansion and on the linked perf suite functions being available under the selftest build configuration.

## Integration Points
Used by `i915_perf_selftests(struct pci_dev *pdev)` in the harness when the `perf_selftests` module parameter is enabled.

## Risks
Perf tests may run on live hardware and often alter PM or scheduling conditions while measuring latency. Registry edits can silently change coverage or module parameter names.

## Test/Build Signals
Compile failures catch missing functions or duplicate generated identifiers. Runtime output is emitted by the individual perf suites, with harness logs showing the selected perf entry name.

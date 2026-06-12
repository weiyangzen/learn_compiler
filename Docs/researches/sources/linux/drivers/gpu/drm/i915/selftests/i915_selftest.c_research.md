# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_selftest.c

## Purpose
Implements the common i915 selftest harness: suite registration expansion, module parameters, global seed/timeout handling, setup/teardown wrappers, subtest filtering, and shared diagnostics.

## Important APIs/Data Structures
- `struct i915_selftest i915_selftest`: global selftest state with timeout, seed, filters, and suite enable flags.
- `struct selftest`: table element holding enabled flag, name, and mock/live function pointer.
- Generated arrays: `mock_selftests[]`, `live_selftests[]`, `perf_selftests[]`.
- Harness APIs: `i915_mock_selftests()`, `i915_live_selftests()`, `i915_perf_selftests()`, `__i915_subtests()`, `__igt_timeout()`, `igt_hexdump()`.

## Control Flow
The file includes the three registry headers repeatedly with different `selftest` macro definitions to generate enums, dispatch tables, and module parameters. `__run_selftests()` seeds randomness, computes timeout jiffies, enables all tests if none were individually selected, and invokes suites in registry order. Live/perf entrypoints wait for GSC/PXP/HuC-related firmware flows where needed, then dispatch. `__i915_subtests()` applies `st_filter`, runs setup, executes each subtest, then runs teardown.

## Dependencies
Depends on driver/GT PM, uncore registers, GSC/HuC firmware state, wait utilities, flush testing, module parameter infrastructure, and the registry headers in this subset.

## Integration Points
This is the main integration point for every i915 mock, live, and perf selftest suite. Helpers such as `i915_subtests()`, `i915_live_subtests()`, timeout macros, and hexdump diagnostics are consumed by the implementation files in this group.

## Risks
Macro-generated registries are order-sensitive and can hide missing coverage if entries are removed. Positive return values and `-ENOTTY` are reserved/magic for module load control, so subtests must return conventional negative errors. Filtering duplicates string parsing logic across caller/subtest names and must remain allocation-safe.

## Test/Build Signals
Module parameters `mock_selftests`, `live_selftests`, `perf_selftests`, `st_random_seed`, `st_timeout`, and `st_filter` drive runtime behavior. Harness logs show selected seed, timeout, and suite/subtest names; teardown failures from `igt_flush_test()` return `-EIO`.

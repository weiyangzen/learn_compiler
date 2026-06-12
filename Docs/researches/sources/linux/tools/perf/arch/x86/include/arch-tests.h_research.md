# Research: sources/linux/tools/perf/arch/x86/include/arch-tests.h

## Purpose
- Declares x86 architecture-specific perf test entry points and suite registration.

## Important APIs/Data Structures
- `test__intel_pt_pkt_decoder()`, `test__intel_pt_hybrid_compat()`, `test__bp_modify()`, `test__amd_ibs_via_core_pmu()`, `test__amd_ibs_period()`, and `test__hybrid()` are declared test callbacks.
- `DECLARE_SUITE(x86_topdown)` declares the topdown suite object.
- `extern struct test_suite *arch_tests[]` exposes the registry consumed by the test runner.

## Control Flow
- The header uses compile-time guards for optional extra instruction-decoder tests.
- It provides declarations only; suite ordering is defined in `tests/arch-tests.c`.

## Dependencies
- Depends on perf test framework declarations in `tests/tests.h`.
- Conditional declarations depend on build feature macros such as `HAVE_EXTRA_TESTS`.

## Integration Points
- Connects x86 test implementation files to the generic `perf test` runner.
- Provides a central declaration point for x86-only tests.

## Risks
- Missing declarations can produce implicit-declaration or link failures as tests are added.
- Feature guards must match the guards used by implementation and registration files.

## Test/Build Signals
- Build signal is successful x86 perf test compilation.
- Runtime signal is `perf test` enumerating the suites registered through `arch_tests[]`.

# Research: sources/linux/tools/perf/arch/x86/tests/arch-tests.c

## Purpose
- Defines and orders the x86 architecture test suites consumed by perf's generic test runner.

## Important APIs/Data Structures
- `suite__intel_pt` groups Intel PT packet decoder and hybrid compatibility tests.
- `DEFINE_SUITE` and `DEFINE_SUITE_EXCLUSIVE` instantiate x86-specific suites.
- `suite__hybrid` wraps hybrid event parsing tests with a skip reason.
- `arch_tests[]` is the NULL-terminated exported registry.

## Control Flow
- Compile-time guards include DWARF unwind, instruction decoder, and breakpoint tests only when supported.
- The registry orders Intel PT, breakpoint, AMD IBS, hybrid, and topdown suites before the NULL terminator.

## Dependencies
- Depends on perf test framework macros and declarations from `arch-tests.h`.
- Feature availability is controlled by `HAVE_DWARF_UNWIND_SUPPORT`, `HAVE_EXTRA_TESTS`, and `__x86_64__`.

## Integration Points
- The generic `perf test` runner discovers x86 suites through `arch_tests[]`.
- Centralizes x86-specific test registration across separate implementation files.

## Risks
- Suite declarations must match implementation symbols or linking fails.
- Guard mismatches can register unavailable tests or omit available coverage.

## Test/Build Signals
- Build signal is successful x86 perf test linkage.
- Runtime signal is `perf test` listing the registered x86 suites in this array.

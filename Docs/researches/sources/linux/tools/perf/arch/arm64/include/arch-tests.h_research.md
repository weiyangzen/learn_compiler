# Research: sources/linux/tools/perf/arch/arm64/include/arch-tests.h

## Purpose
Declares ARM64 architecture-specific perf tests and the architecture test suite list.

## Important APIs/Data Structures
- Forward declares `struct test_suite`.
- Declares `test__cpuid_match()`.
- Declares `extern struct test_suite *arch_tests[];`.

## Control Flow
The header provides declarations only; `arch-tests.c` defines the suite array and test implementations provide callable tests.

## Dependencies
Used by ARM64 test sources and generic perf test registration.

## Integration Points
Connects `cpuid-match.c` and `arch-tests.c` with the common perf test framework.

## Risks
Prototype mismatch would break builds or test calls. The suite array must stay null-terminated in its definition.

## Test/Build Signals
ARM64 perf test builds should include CPUID matching and optional DWARF unwind suites.

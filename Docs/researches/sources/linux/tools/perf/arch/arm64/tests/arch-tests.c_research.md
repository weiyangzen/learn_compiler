# Research: sources/linux/tools/perf/arch/arm64/tests/arch-tests.c

## Purpose
Defines the ARM64-specific perf test suite array and CPUID match suite registration.

## Important APIs/Data Structures
- `DEFINE_SUITE("arm64 CPUID matching", cpuid_match)` creates the CPUID suite object.
- `arch_tests[]` includes optional `suite__dwarf_unwind`, `suite__cpuid_match`, and a terminating `NULL`.

## Control Flow
Generic perf test discovery walks `arch_tests[]` to enumerate ARM64 architecture tests.

## Dependencies
Includes common test declarations and `arch-tests.h`. DWARF entry is gated by `HAVE_DWARF_UNWIND_SUPPORT`.

## Integration Points
Registers ARM64 arch tests with the perf test framework.

## Risks
Suite declarations must match linked test objects. Conditional DWARF support must align with build configuration.

## Test/Build Signals
`perf test` on ARM64 should list CPUID matching and, when enabled, DWARF unwind tests.

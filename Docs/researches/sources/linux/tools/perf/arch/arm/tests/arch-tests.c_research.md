# Research: sources/linux/tools/perf/arch/arm/tests/arch-tests.c

## Purpose
Defines the ARM-specific perf test suite array.

## Important APIs/Data Structures
- `arch_tests[]` contains `suite__dwarf_unwind` when `HAVE_DWARF_UNWIND_SUPPORT` is set, always includes `suite__vectors_page`, and ends with `NULL`.

## Control Flow
Generic perf test enumeration walks this null-terminated array to discover ARM tests.

## Dependencies
Includes perf test declarations and `arch-tests.h`. DWARF unwind entry depends on build-time feature configuration.

## Integration Points
Registers ARM arch tests with the common perf test framework.

## Risks
Conditional entries must match available suite definitions; enabling DWARF support without the suite object would break linking.

## Test/Build Signals
`perf test` on ARM should list the vectors page test and, when configured, the DWARF unwind test.

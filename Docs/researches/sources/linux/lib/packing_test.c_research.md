# Research: sources/linux/lib/packing_test.c

## Purpose
`packing_test.c` is a KUnit suite validating the generic packing library's scalar and structure-field conversion behavior.

## Important APIs/Data Structures
- `struct packing_test_case` describes one scalar pack/unpack fixture.
- `cases[]` enumerates expected packed buffers, u64 values, bit ranges, buffer sizes, and quirk masks.
- `test_fields[]` defines packed field mappings for `struct test_data`.
- KUnit cases cover `pack()`, `unpack()`, `pack_fields()`, and `unpack_fields()`.

## Control Flow
Parameterized KUnit tests allocate or use a packed buffer, call the library function with fixture parameters, and compare either bytes or scalar values. Field tests pack a populated `struct test_data` into an expected byte buffer and unpack another byte buffer back into individual fields.

## Dependencies
The test depends on KUnit, `linux/packing.h`, fixture generation through `KUNIT_ARRAY_PARAM_DESC`, and KUnit assertion/comparison macros.

## Integration Points
The suite is registered as `packing` via `kunit_test_suite()`, providing direct regression coverage for `packing.c`.

## Risks
The suite focuses on successful conversions and does not cover invalid argument errors, truncation warnings, or overlapping field descriptors. Expected byte arrays must be kept in sync with any intentional semantic changes to quirk interpretation.

## Test/Build Signals
Running KUnit should report the `packing` suite with parameterized scalar pack/unpack cases and two field tests. Failures identify mismatched bytes, unexpected return codes, or incorrect unpacked field values.


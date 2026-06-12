# Research: sources/linux/lib/tests/uuid_kunit.c

## Purpose
This KUnit file validates UUID and GUID string parsing for valid inputs, endian-specific in-memory layouts, and malformed strings.

## Important APIs/Data Structures
`struct test_uuid_data` pairs one canonical UUID string with expected `guid_t` and `uuid_t` values. Valid expectations are built with `GUID_INIT()` and `UUID_INIT()`. Tests call `guid_parse()`, `uuid_parse()`, `guid_equal()`, and `uuid_equal()`.

## Control Flow
`uuid_test_guid_valid()` and `uuid_test_uuid_valid()` loop over valid cases, parse the string, and compare against expected little-endian GUID and big-endian UUID layouts respectively. Invalid tests loop over strings with missing hyphens, invalid hex characters, or insufficient data and expect `-EINVAL`.

## Dependencies
The file depends on KUnit and `linux/uuid.h`.

## Integration Points
It registers suite `uuid` through `kunit_test_suite()`. It directly tests the parsing routines implemented in `sources/linux/lib/uuid.c`.

## Risks
GUID and UUID byte ordering differs; a parser can accept valid text while filling bytes in the wrong order. Validation also relies on exact canonical hyphen placement and 32 hex digits.

## Test/Build Signals
Passing tests show valid canonical strings parse into both expected byte orders and malformed strings are rejected with `-EINVAL`.

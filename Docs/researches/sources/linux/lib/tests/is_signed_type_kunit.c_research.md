# Research: sources/linux/lib/tests/is_signed_type_kunit.c

## Purpose
This KUnit suite verifies the `is_signed_type()` compiler helper across scalar C types, enums, and pointer types.

## Important APIs/data structures
The target API is `is_signed_type()` from `<linux/compiler.h>`. The file defines `enum unsigned_enum` with only positive constants and `enum signed_enum` with a negative constant to test enum signedness inference.

## Control flow
`is_signed_type_test()` runs a linear set of `KUNIT_EXPECT_EQ()` checks for `bool`, signed and unsigned character/integer types, `char`, signed and unsigned long variants, both enum types, `void *`, and `const char *`.

## Dependencies
The file includes `<kunit/test.h>` and `<linux/compiler.h>`. It relies on compiler treatment of plain `char`; this test expects `is_signed_type(char)` to be false in this build context.

## Integration points
The suite name is `"is_signed_type"` and registration uses `kunit_test_suite(is_signed_type_test_suite)`. The Makefile builds it via `obj-$(CONFIG_IS_SIGNED_TYPE_KUNIT_TEST) += is_signed_type_kunit.o`.

## Risks
Plain `char` signedness can be architecture/compiler-option dependent, so this expectation is a portability-sensitive signal. Enum signedness also follows compiler representation choices constrained by constants. Pointer checks assert the helper treats pointer types as not signed.

## Test/build signals
Passing requires exact boolean classification for all listed types. Build success requires `CONFIG_IS_SIGNED_TYPE_KUNIT_TEST`.

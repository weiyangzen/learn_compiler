# Research: sources/linux/lib/tests/bitfield_kunit.c

## Purpose
This KUnit suite verifies the bitfield encode/get helpers for unsigned native-endian and little/big-endian integer types. It checks constant masks, variable masks, byte-order conversions, and compile-time validation behavior.

## Important APIs/data structures
The test targets helpers from `<linux/bitfield.h>` such as `u8_encode_bits()`, `u16_encode_bits()`, `u32_encode_bits()`, `u64_encode_bits()`, matching `*_get_bits()` helpers, and endian forms like `le16_encode_bits()` and `be64_get_bits()`. Macros `CHECK_ENC_GET_U`, `CHECK_ENC_GET_LE`, `CHECK_ENC_GET_BE`, `CHECK_ENC_GET`, and `CHECK` define the repeated assertions.

## Control flow
`test_bitfields_constants()` checks literal masks and expected encoded values for 8-, 16-, 32-, and 64-bit fields. `test_bitfields_variables()` iterates all representable values for selected masks and verifies shifting by `__ffs64(mask)`. An optional `TEST_BITFIELD_COMPILE` block contains intentionally invalid calls for compile-failure experiments.

## Dependencies
The file includes `<kunit/test.h>` and `<linux/bitfield.h>`, uses endian conversion helpers such as `cpu_to_le16()` and `be64_to_cpu()`, and relies on KUnit assertions. Its object has a Makefile-specific `DISABLE_STRUCTLEAK_PLUGIN` flag.

## Integration points
The suite name is `"bitfields"` and it is registered with `kunit_test_suites(&bitfields_test_suite)`. The Makefile builds it through `obj-$(CONFIG_BITFIELD_KUNIT) += bitfield_kunit.o`.

## Risks
Many checks are macro-expanded, so diagnostic locations can point into macros rather than the original scenario. The compile-failure block is disabled by default and is not normal runtime coverage. Endian helper expectations must be kept in sync with type-width-specific APIs.

## Test/build signals
Passing runtime signals are successful constant and variable encode/get assertions. Build signals include successful compilation with `CONFIG_BITFIELD_KUNIT`; intentionally enabling `TEST_BITFIELD_COMPILE` should produce compile diagnostics for invalid fields.

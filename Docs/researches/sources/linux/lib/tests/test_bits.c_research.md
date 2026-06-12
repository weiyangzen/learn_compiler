# Research: sources/linux/lib/tests/test_bits.c

## Purpose
This KUnit file validates bit and mask macros from `linux/bits.h`, especially typed `BIT_*` and `GENMASK_*` helpers.

## Important APIs/Data Structures
Compile-time `static_assert()` checks use `_Generic` through `assert_type()` to confirm result types and boundary values for `BIT_U8`, `BIT_U16`, `BIT_U32`, `BIT_U64`, `GENMASK`, `GENMASK_ULL`, and typed `GENMASK_U*` forms. Runtime KUnit cases cover `__GENMASK`, `__GENMASK_ULL`, public `GENMASK` variants, `GENMASK_U128` under `CONFIG_ARCH_SUPPORTS_INT128`, and `GENMASK_INPUT_CHECK`.

## Control Flow
The suite first performs compile-time validation before any KUnit code runs. Runtime cases compare expected masks for representative ranges. The 128-bit case is compiled only when the architecture supports `__int128`; it checks both low and high portions by shifting/casting. `TEST_GENMASK_FAILURES` blocks intentionally contain expressions that should fail compilation when enabled.

## Dependencies
The file depends on KUnit, `linux/bits.h`, fixed-width integer typedefs, compiler support for `_Generic`, and optionally architecture support for 128-bit integers.

## Integration Points
It registers the `bits-test` suite with `kunit_test_suite(bits_test_suite)`. It is a direct test client for public bit-mask macros and their internal raw forms.

## Risks
Mask helpers are heavily used in register and bitfield code; type regressions can silently truncate masks. Boundary errors at bit 31, 63, or 127 are especially risky. The failure-test block is disabled by default because enabling it is expected to break compilation.

## Test/Build Signals
Build success proves the static type/value assertions hold. KUnit runtime success proves representative masks and input-check expressions evaluate as expected on the target architecture.

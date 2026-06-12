# Research: sources/linux/lib/math/tests/Makefile

## Purpose
This Makefile maps math KUnit configuration symbols to their test object files. It is the build control point for the math helper unit tests in this directory.

## Important APIs/Data Structures
The build mappings are `CONFIG_GCD_KUNIT_TEST` to `gcd_kunit.o`, `CONFIG_INT_LOG_KUNIT_TEST` to `int_log_kunit.o`, `CONFIG_INT_POW_KUNIT_TEST` to `int_pow_kunit.o`, `CONFIG_INT_SQRT_KUNIT_TEST` to `int_sqrt_kunit.o`, `CONFIG_PRIME_NUMBERS_KUNIT_TEST` to `prime_numbers_kunit.o`, and `CONFIG_RATIONAL_KUNIT_TEST` to `rational_kunit.o`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` line and compiles only enabled KUnit suites. There is no runtime control flow in the Makefile itself.

## Dependencies
It depends on Kbuild and on KUnit test configuration symbols defined elsewhere in the kernel configuration. It is reached because the parent math Makefile includes `obj-y += tests/`.

## Integration Points
The listed objects register KUnit suites through `kunit_test_suite` in their C files. This Makefile connects those registration units to the kernel test build.

## Risks
If a test source is renamed or a Kconfig symbol changes, the suite silently stops building. Because the parent directory always descends into `tests/`, disabled symbols are the expected way to omit tests.

## Test/Build Signals
Enabling each KUnit symbol should produce the matching object file and expose the corresponding KUnit suite name at test runtime.

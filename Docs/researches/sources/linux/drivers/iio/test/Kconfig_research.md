# Research: sources/linux/drivers/iio/test/Kconfig

## Purpose
This Kconfig file defines optional KUnit test targets for IIO helper code: gain-time-scale, rescale, formatting, and multiply helpers.

## Important APIs/Data Structures
- `CONFIG_IIO_GTS_KUNIT_TEST` selects `IIO_GTS_HELPER`.
- `CONFIG_IIO_RESCALE_KUNIT_TEST` depends on both `KUNIT` and `IIO_RESCALE`.
- `CONFIG_IIO_FORMAT_KUNIT_TEST` and `CONFIG_IIO_MULTIPLY_KUNIT_TEST` depend on `KUNIT`.
- Each entry defaults to `KUNIT_ALL_TESTS` and can be built as a module or built-in test.

## Control Flow
There is no runtime control flow. At configuration time, these symbols decide whether the corresponding KUnit test objects are compiled by the directory Makefile.

## Dependencies
All entries depend on KUnit. Rescale additionally requires the rescale framework, and GTS selects the helper under test. The file is part of the IIO subsystem test menu included from higher-level IIO Kconfig.

## Integration Points
The symbols map directly to object selections in `drivers/iio/test/Makefile`. They also integrate with KUnit's `KUNIT_ALL_TESTS` umbrella so broad KUnit configurations automatically include these tests.

## Risks
Alphabetical ordering is requested in comments but the current order mixes rescale before format/multiply, so future additions may worsen maintainability. Dependencies must track helper refactors; missing `select` or `depends on` entries can cause unresolved symbols in KUnit builds.

## Test/Build Signals
Configuration tests should enable each symbol independently and through `KUNIT_ALL_TESTS`. Build failures in `iio-test-*.o` usually indicate stale dependencies or helper API changes.

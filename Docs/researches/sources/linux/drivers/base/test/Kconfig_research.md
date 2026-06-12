# Research: sources/linux/drivers/base/test/Kconfig

## Purpose

This `Kconfig` file defines configuration switches for driver-core test modules under `drivers/base/test`. It is the build-time entry point for enabling the asynchronous probe test module and the listed KUnit suites.

## Important APIs/Data Structures

- `config TEST_ASYNC_DRIVER_PROBE` builds the standalone module `test_async_driver_probe.ko`.
- `config DM_KUNIT_TEST` enables KUnit tests for the device model and defaults on when `KUNIT_ALL_TESTS` is enabled.
- `config DRIVER_PE_KUNIT_TEST` enables KUnit tests for the property-entry/software-node property API, also defaulting on under `KUNIT_ALL_TESTS`.
- The declarations are data for Kconfig rather than runtime code, but they govern which listed `.c` files are compiled and linked.

## Control Flow

- Kconfig evaluation decides whether the test objects in the sibling `Makefile` become part of the build.
- `TEST_ASYNC_DRIVER_PROBE` is `tristate` with `depends on m`, forcing it into module form rather than built-in.
- The two KUnit options are `tristate` gated by `depends on KUNIT`, and their defaults mean a broad KUnit build will pick them up automatically.

## Dependencies

- Depends on the global Kconfig system and symbols such as `m`, `KUNIT`, and `KUNIT_ALL_TESTS`.
- Feeds directly into `sources/linux/drivers/base/test/Makefile`.

## Integration Points

- Controls whether `platform-device-test.c`, `root-device-test.c`, `property-entry-test.c`, and `test_async_driver_probe.c` are compiled.
- Integrates with kernel test selection workflows, especially `KUNIT_ALL_TESTS`.

## Risks

- `depends on m` for `TEST_ASYNC_DRIVER_PROBE` means users expecting a built-in test may be surprised; the module-only restriction is intentional because the test measures asynchronous probing behavior in a live module context.
- The KUnit defaults can increase build/test surface automatically when `KUNIT_ALL_TESTS` is set.

## Test/Build Signals

- The file itself is a build signal: if these symbols are visible in menuconfig, the corresponding tests are available.
- Successful selection of `DM_KUNIT_TEST` and `DRIVER_PE_KUNIT_TEST` should cause the Makefile to compile the linked KUnit objects.
- Successful selection of `TEST_ASYNC_DRIVER_PROBE` should produce `test_async_driver_probe.ko`.

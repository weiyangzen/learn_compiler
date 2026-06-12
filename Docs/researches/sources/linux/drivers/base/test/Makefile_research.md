# Research: sources/linux/drivers/base/test/Makefile

## Purpose

This `Makefile` maps the test-oriented Kconfig symbols in the same directory to concrete object files. It is the build glue that turns the device-model and property-entry test sources into modules or KUnit objects.

## Important APIs/Data Structures

- `obj-$(CONFIG_TEST_ASYNC_DRIVER_PROBE) += test_async_driver_probe.o` ties the async probe test module to its config switch.
- `obj-$(CONFIG_DM_KUNIT_TEST)` selects `root-device-test.o` and `platform-device-test.o`.
- `obj-$(CONFIG_DRIVER_PE_KUNIT_TEST)` selects `property-entry-test.o`.
- `CFLAGS_property-entry-test.o += $(DISABLE_STRUCTLEAK_PLUGIN)` applies a per-object build flag adjustment for the property-entry tests.

## Control Flow

- During kbuild evaluation, each `obj-$(CONFIG_...)` line expands either to the object or to nothing depending on Kconfig.
- The per-file `CFLAGS_` override is applied only when compiling `property-entry-test.c`.

## Dependencies

- Depends on symbols declared in `sources/linux/drivers/base/test/Kconfig`.
- Depends on the kernel build system’s object aggregation rules and per-file flag injection.

## Integration Points

- Directly drives compilation of the listed test sources.
- The `DISABLE_STRUCTLEAK_PLUGIN` override is an integration point with compiler/plugin hardening infrastructure, likely needed because the test intentionally inspects copied property data layouts.

## Risks

- Build coverage is only as complete as the corresponding Kconfig selections; unselected tests silently disappear.
- The special `CFLAGS_property-entry-test.o` line is easy to miss during refactors but may be necessary for stable test behavior.

## Test/Build Signals

- The file is itself a build manifest: object presence in the resulting build is the primary signal.
- If `property-entry-test.o` fails without the structleak override, this file is the relevant place to diagnose the issue.

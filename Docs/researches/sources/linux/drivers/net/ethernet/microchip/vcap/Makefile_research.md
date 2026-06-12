# Research: sources/linux/drivers/net/ethernet/microchip/vcap/Makefile

## Purpose

This Makefile defines the object composition for the common Microchip VCAP library, optional debugfs support, and optional KUnit tests.

## Important APIs/data structures

- `obj-$(CONFIG_VCAP) += vcap.o` builds the common VCAP composite object when the VCAP library is enabled.
- `vcap-y += vcap_api.o vcap_tc.o` always contributes the core API and TC integration objects to `vcap.o`.
- `vcap-$(CONFIG_DEBUG_FS) += vcap_api_debugfs.o` adds debugfs support to the composite object when debugfs is enabled.
- `obj-$(CONFIG_VCAP_KUNIT_TEST) += vcap_model_kunit.o` builds KUnit tests when selected.

## Control flow

Kbuild expands the `obj-*` and `vcap-*` variables based on configuration. When `CONFIG_VCAP` is enabled, `vcap.o` is assembled from the active `vcap-y` members. If `CONFIG_DEBUG_FS` is enabled, debugfs support joins the composite. If `CONFIG_VCAP_KUNIT_TEST` is enabled, the KUnit object is built separately.

## Dependencies

- Depends on symbols defined in `Kconfig`: `CONFIG_VCAP` and `CONFIG_VCAP_KUNIT_TEST`.
- Depends on the global `CONFIG_DEBUG_FS` symbol for optional debugfs object inclusion.
- Assumes sibling source files `vcap_api.c`, `vcap_tc.c`, `vcap_api_debugfs.c`, and `vcap_model_kunit.c` exist in the same directory.

## Integration points

- Platform drivers such as Sparx5 link against the common VCAP API and TC helper code provided by `vcap.o`.
- Sparx5 debugfs integration depends on `vcap_api_debugfs.o` being included when debugfs is enabled.
- KUnit test builds use this file to include the model test object alongside the library.

## Risks

- Missing `CONFIG_VCAP` in a platform driver's dependency chain can leave unresolved common VCAP symbols.
- Debugfs callbacks in platform code must still compile in non-debugfs builds because `vcap_api_debugfs.o` is omitted.
- The extra double space before `vcap_model_kunit.o` is harmless to make parsing but may be noticed by style tools.

## Test/build signals

- Build with `CONFIG_VCAP=y` should produce `vcap.o` containing core API and TC objects.
- Build with `CONFIG_DEBUG_FS=y` should include `vcap_api_debugfs.o` in the composite.
- Build with `CONFIG_VCAP_KUNIT_TEST=y` should compile `vcap_model_kunit.o`.
- Link tests from Sparx5 or other Microchip drivers validate that the composite exports the expected common VCAP APIs.

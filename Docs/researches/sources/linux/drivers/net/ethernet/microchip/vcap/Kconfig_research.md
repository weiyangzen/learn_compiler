# Research: sources/linux/drivers/net/ethernet/microchip/vcap/Kconfig

## Purpose

This Kconfig file defines build-time configuration for the common Microchip VCAP library and its KUnit tests. It is scoped under `NET_VENDOR_MICROCHIP` and lets Microchip switch drivers share a common TCAM/rule-management implementation.

## Important APIs/data structures

- `config VCAP` is a boolean option named "VCAP (Versatile Content-Aware Processor) library". Its help text documents VCAP concepts: programmable key fields, action fields, counters, lookups, and per-port lookup keyset configuration.
- `config VCAP_KUNIT_TEST` is a boolean option for KUnit tests of the VCAP library.
- `VCAP_KUNIT_TEST` depends on `KUNIT`, `KUNIT=y`, and `VCAP=y`, selects `DEBUG_FS`, and defaults to `KUNIT_ALL_TESTS`.

## Control flow

Kconfig evaluation exposes `VCAP` only when `NET_VENDOR_MICROCHIP` is active. If enabled, `CONFIG_VCAP` drives the Makefile to build the common VCAP library. `VCAP_KUNIT_TEST` becomes available when KUnit and built-in VCAP conditions are met, causing the KUnit model test object to build and debugfs support to be selected.

## Dependencies

- Depends on the surrounding networking vendor menu symbol `NET_VENDOR_MICROCHIP`.
- `VCAP_KUNIT_TEST` depends on KUnit infrastructure and a built-in VCAP library.
- Selects `DEBUG_FS` for the test configuration.
- Coupled to `Makefile` symbols `CONFIG_VCAP` and `CONFIG_VCAP_KUNIT_TEST`.

## Integration points

- Microchip switch drivers that use VCAP rely on `CONFIG_VCAP` being enabled so `vcap_api.o`, `vcap_tc.o`, and optional debugfs support are linked.
- KUnit test selection integrates with kernel test builds and `KUNIT_ALL_TESTS`.
- The help text describes the platform-independent contract implemented by the common VCAP library and used by Sparx5 platform glue.

## Risks

- Drivers depending on VCAP must express their Kconfig dependency/select relationship elsewhere; this file only defines the library symbol.
- `VCAP_KUNIT_TEST` is constrained to `VCAP=y`, so module-only or disabled VCAP configurations will not run these tests.
- Selecting `DEBUG_FS` for tests can alter build configuration and expose code paths not present in production configurations without debugfs.

## Test/build signals

- `CONFIG_VCAP=y` or `m` should build the common library objects according to the Makefile.
- `CONFIG_VCAP_KUNIT_TEST=y` in a built-in KUnit build should compile and run `vcap_model_kunit.o`.
- Kconfig dependency testing should verify that VCAP options appear only under Microchip vendor networking and that invalid KUnit combinations are hidden.

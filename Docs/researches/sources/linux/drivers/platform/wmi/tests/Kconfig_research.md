# Research: sources/linux/drivers/platform/wmi/tests/Kconfig

## Purpose
This Kconfig file defines optional KUnit tests for ACPI-WMI marshalling and string conversion helpers.

## Important APIs/data structures
It defines `ACPI_WMI_MARSHALLING_KUNIT_TEST` and `ACPI_WMI_STRING_KUNIT_TEST`, both tristate symbols depending on `KUNIT` and defaulting to `KUNIT_ALL_TESTS`.

## Control flow
When KUnit is enabled, each symbol can be selected individually unless `KUNIT_ALL_TESTS` selects it by default. The tests build as modules or built-ins according to tristate resolution.

## Dependencies
The file depends on Kconfig, KUnit, and the parent WMI Kconfig inclusion. The test source files depend on the WMI helper implementation and kernel KUnit infrastructure.

## Integration points
`drivers/platform/wmi/Kconfig` sources this file inside the `ACPI_WMI` menu. `tests/Makefile` consumes these symbols to build `marshalling_kunit.o` and `string_kunit.o`.

## Risks
If the tests are selected without the relevant helper symbols being available, build linkage would fail; the current tree ties them to the WMI tests directory and KUnit visibility exports.

## Test/build signals
Expected signals are visible Kconfig options under the ACPI-WMI menu and built KUnit suites named `wmi_marshalling` and `wmi_string` when selected.

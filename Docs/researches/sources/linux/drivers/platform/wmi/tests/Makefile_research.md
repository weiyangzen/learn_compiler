# Research: sources/linux/drivers/platform/wmi/tests/Makefile

## Purpose
This Makefile builds the ACPI-WMI KUnit test objects according to their Kconfig selections.

## Important APIs/data structures
`wmi_marshalling_kunit-y := marshalling_kunit.o` and `wmi_string_kunit-y := string_kunit.o` define the object lists. `obj-$(CONFIG_ACPI_WMI_MARSHALLING_KUNIT_TEST)` and `obj-$(CONFIG_ACPI_WMI_STRING_KUNIT_TEST)` gate the suites.

## Control flow
Kbuild descends into the directory from the parent WMI Makefile, resolves the two test symbols, and links each selected test object into its corresponding KUnit module or built-in object.

## Dependencies
The file depends on kbuild and on Kconfig symbols from `tests/Kconfig`.

## Integration points
It connects `marshalling_kunit.c` and `string_kunit.c` to the KUnit framework and the WMI helper implementation.

## Risks
Object naming must stay synchronized with the test source filenames and Kconfig symbols. The directory comment references `linux/drivers/platform/x86/wmi/tests`, but the actual path is `drivers/platform/wmi/tests`; this is cosmetic but could confuse maintainers.

## Test/build signals
Successful selection produces KUnit suites for WMI marshalling and WMI string conversion. Build failures here usually indicate missing KUnit support, stale object names, or helper export changes.

# Research: sources/linux/drivers/virt/nitro_enclaves/Kconfig

## Purpose
Defines Amazon Nitro Enclaves driver and optional KUnit test configuration.

## Important APIs/Data Structures
`config NITRO_ENCLAVES` is a tristate prompt depending on `(ARM64 || X86) && HOTPLUG_CPU && PCI && SMP`. `config NITRO_ENCLAVES_MISC_DEV_TEST` is a bool KUnit test option depending on `NITRO_ENCLAVES && KUNIT=y` and defaulting to `KUNIT_ALL_TESTS`.

## Control Flow
Selecting Nitro Enclaves enables the PCI/misc enclave lifetime-management driver. Selecting the test option includes `ne_misc_dev_test.c` into `ne_misc_dev.c`.

## Dependencies
Requires CPU hotplug, PCI, SMP, and supported architecture. Tests require built-in KUnit.

## Integration Points
Sourced by the virt driver Kconfig hierarchy and consumed by the Nitro Enclaves Makefile.

## Risks
CPU hotplug is a hard dependency because the driver offlines CPUs into the enclave pool. The test file is included into the production C file, so test symbol boundaries must remain controlled by Kconfig.

## Test/Build Signals
Config tests should verify symbol visibility and that `NITRO_ENCLAVES_MISC_DEV_TEST` is available only for KUnit-enabled builds.

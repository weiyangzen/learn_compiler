# Research: sources/linux/drivers/fpga/tests/Kconfig

## Purpose
This Kconfig fragment declares the FPGA subsystem KUnit test option. It provides a single tristate symbol controlling unit tests for the FPGA manager, bridge, and region frameworks.

## Important APIs/Data Structures
The symbol is `FPGA_KUNIT_TESTS`. It is visible as "KUnit test for the FPGA subsystem" unless `KUNIT_ALL_TESTS` is selected, depends on `FPGA`, `FPGA_REGION`, `FPGA_BRIDGE`, and `KUNIT=y`, and defaults to `KUNIT_ALL_TESTS`.

## Control Flow
Kconfig evaluates this option during kernel configuration. When enabled, the corresponding Makefile compiles the FPGA KUnit test objects. There is no runtime code in this file.

## Dependencies
Dependencies enforce that the FPGA core, region framework, bridge framework, and built-in KUnit support are available before the tests can be selected.

## Integration Points
The symbol is consumed by `sources/linux/drivers/fpga/tests/Makefile`, which adds `fpga-mgr-test.o`, `fpga-bridge-test.o`, and `fpga-region-test.o` to the build.

## Risks
The dependency on `KUNIT=y` means module-only KUnit configurations may not expose this option. Test coverage is limited to the objects named in the Makefile and does not directly cover the hardware-specific SPI, DFL, or SoCFPGA drivers.

## Test/Build Signals
Build signal is `CONFIG_FPGA_KUNIT_TESTS=y` or `m` causing the listed KUnit objects to compile. Runtime signal is KUnit execution of the FPGA subsystem suites when the configured test environment runs them.

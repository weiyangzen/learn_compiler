# Research: sources/linux/drivers/fpga/tests/Makefile

## Purpose
This Makefile connects the FPGA KUnit configuration symbol to the test object files that should be built for the FPGA subsystem.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_FPGA_KUNIT_TESTS) += fpga-mgr-test.o fpga-bridge-test.o fpga-region-test.o`. The object names correspond to tests for the manager, bridge, and region frameworks.

## Control Flow
Kbuild expands `obj-$(CONFIG_FPGA_KUNIT_TESTS)` during compilation. If the symbol is disabled, none of the listed objects are built. If it is enabled as built-in or module according to Kconfig rules, Kbuild includes the three test objects.

## Dependencies
It depends on the Kconfig symbol defined in the adjacent `Kconfig` file and on the existence of the three test source files elsewhere in the FPGA tests directory. It also relies on normal kernel Kbuild infrastructure.

## Integration Points
This Makefile is included from the parent FPGA drivers build when the tests directory is traversed. It provides build-time linkage for KUnit tests that exercise `fpga-mgr.c`, `fpga-bridge.c`, and `fpga-region.c`.

## Risks
Adding new FPGA framework tests requires updating this list; otherwise they will not build. Hardware-specific drivers in this research group are not represented here, so successful KUnit builds do not validate SPI, DFL, MAX10, or SoCFPGA programming flows.

## Test/Build Signals
The build signal is the presence of `fpga-mgr-test.o`, `fpga-bridge-test.o`, and `fpga-region-test.o` in the compiled objects when `CONFIG_FPGA_KUNIT_TESTS` is enabled. Runtime KUnit output confirms whether the suites linked by these objects execute.

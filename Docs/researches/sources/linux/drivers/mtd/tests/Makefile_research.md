# Research: sources/linux/drivers/mtd/tests/Makefile

## Purpose
This Makefile defines how MTD test modules are built when `CONFIG_MTD_TESTS` is enabled. It also wires each composite module name to its implementation object.

## Important APIs/data structures
The key build variables are `obj-$(CONFIG_MTD_TESTS)` and module object mappings such as `mtd_oobtest-objs := oobtest.o`. `mtd_test.o` is added alongside multiple test modules so shared helper symbols are available.

## Control flow
Kbuild evaluates `CONFIG_MTD_TESTS`; when enabled, it builds OOB, page, read, speed, stress, subpage, torture, NAND ECC, and NAND bit error modules. The `*-objs` assignments rename source objects into module names.

## Dependencies
The Makefile depends on Kbuild conventions and the source files in the same directory. The C test modules depend on `mtd_test.o` helper exports and kernel module infrastructure.

## Integration points
This file is reached from the parent MTD build. It controls which `.ko` modules are available to users for destructive and non-destructive MTD testing.

## Risks
Adding `mtd_test.o` repeatedly to `obj-y` style lists can be confusing but follows the existing module build pattern here. A missing `*-objs` mapping would change module names or fail the build.

## Test/build signals
With `CONFIG_MTD_TESTS=m`, expected outputs include `mtd_oobtest`, `mtd_pagetest`, `mtd_readtest`, `mtd_speedtest`, `mtd_stresstest`, `mtd_subpagetest`, `mtd_torturetest`, `mtd_nandecctest`, and `mtd_nandbiterrs`.

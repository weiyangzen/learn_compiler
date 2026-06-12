# Research: sources/linux/drivers/soc/sophgo/Kconfig

## Purpose
This Kconfig file defines the build-time menu and configuration symbols for Sophgo SoC support drivers in this directory.

## Important APIs/data structures
The file defines `SOPHGO_CV1800_RTCSYS` and `SOPHGO_SG2044_TOPSYS`, both tristate options that select `MFD_CORE`. The menu is visible when `ARCH_SOPHGO` or `COMPILE_TEST` is enabled.

## Control flow
Kconfig evaluation gates the Sophgo menu, presents the two driver options, and propagates selected dependencies to the build. There is no runtime control flow.

## Dependencies
Both options depend implicitly on the enclosing `ARCH_SOPHGO || COMPILE_TEST` condition and select the MFD core because the drivers instantiate child devices through MFD cells.

## Integration points
The selected symbols are consumed by `sources/linux/drivers/soc/sophgo/Makefile` to include `cv1800-rtcsys.o` and `sg2044-topsys.o`. Help text also establishes module names for modular builds.

## Risks
Because both symbols select `MFD_CORE`, dependency changes in MFD infrastructure can affect these drivers. The menu-level architecture guard means non-Sophgo builds need `COMPILE_TEST` for coverage.

## Test/build signals
Useful build checks are `ARCH_SOPHGO=y` with each driver built-in, `m`, and disabled, plus `COMPILE_TEST` builds on other architectures to catch missing includes or overly broad architecture assumptions.

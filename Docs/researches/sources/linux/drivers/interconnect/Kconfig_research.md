# Research: sources/linux/drivers/interconnect/Kconfig

## Purpose
This Kconfig file defines the top-level options for Linux's on-chip interconnect management framework. It enables the generic framework, includes provider-family submenus, and defines options for clock-backed interconnect nodes and KUnit tests.

## Important APIs/Data Structures
- `menuconfig INTERCONNECT` is the top-level boolean gate for the interconnect framework.
- `source` lines include `imx`, `mediatek`, `qcom`, and `samsung` provider Kconfig files.
- `config INTERCONNECT_CLK` enables clock wrappers for interconnect nodes and depends on `COMMON_CLK`.
- `config INTERCONNECT_KUNIT_TEST` builds the generic interconnect KUnit suite and depends on `KUNIT`.

## Control Flow
There is no runtime control flow. At configuration time, enabling `INTERCONNECT` exposes provider-specific Kconfig files and subordinate options. The KUnit test option defaults to `KUNIT_ALL_TESTS`.

## Dependencies
The top-level framework has no explicit dependency in this file. The clock wrapper depends on common clock support, and the test option depends on KUnit.

## Integration Points
This file controls whether `drivers/interconnect/Makefile` can build the generic core, provider directories, clock wrapper, and KUnit test object. Provider Kconfig files extend the menu only inside the `if INTERCONNECT` block.

## Risks
Provider options are hidden unless `INTERCONNECT` is enabled, so defconfig coverage must include the top-level gate. Test builds require both `INTERCONNECT` and `KUNIT`; otherwise `INTERCONNECT_KUNIT_TEST` is unavailable.

## Test/Build Signals
Useful build signals include configurations with `INTERCONNECT=y`, provider symbols enabled, `INTERCONNECT_CLK=m/y` with `COMMON_CLK`, and `INTERCONNECT_KUNIT_TEST=y/m` under KUnit.

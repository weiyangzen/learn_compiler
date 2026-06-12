# Research: sources/linux/drivers/firmware/cirrus/Kconfig

## Purpose
This Kconfig file declares the Cirrus firmware DSP support symbols and the optional KUnit test configuration. It keeps the core DSP support symbol internal-looking (`tristate`, default `n`) and exposes a selectable KUnit test entry.

## Important APIs/Data Structures
Kconfig has no runtime APIs, but it defines:
- `FW_CS_DSP`: tristate core Cirrus DSP firmware support.
- `FW_CS_DSP_KUNIT_TEST_UTILS`: tristate utility module for KUnit test helpers.
- `FW_CS_DSP_KUNIT_TEST`: tristate user-visible KUnit tests for `cs_dsp`, dependent on `KUNIT`, `REGMAP`, and `FW_CS_DSP`, defaulting to `KUNIT_ALL_TESTS`, and selecting the utility module.

## Control Flow
Configuration flow starts with `FW_CS_DSP`, which is disabled by default and is expected to be selected by users of the DSP support. Enabling `FW_CS_DSP_KUNIT_TEST` requires the KUnit framework, regmap, and core DSP support, and automatically selects `FW_CS_DSP_KUNIT_TEST_UTILS`.

## Dependencies
The test symbol depends directly on `KUNIT`, `REGMAP`, and `FW_CS_DSP`. The utility symbol has no dependency in this file because it is selected by the test symbol.

## Integration Points
These symbols drive `sources/linux/drivers/firmware/cirrus/Makefile` and `sources/linux/drivers/firmware/cirrus/test/Makefile`. `FW_CS_DSP` compiles `cs_dsp.o`; KUnit symbols compile the mock utility and test object groups.

## Risks
Because the core symbol defaults to `n` and has no prompt, platform/audio drivers must select or otherwise enable it or the exported `FW_CS_DSP` namespace symbols will be unavailable. The test utility symbol can be enabled as a separate tristate, so namespace imports and module build combinations need to remain coherent. Compile-time testing requires REGMAP and KUnit support.

## Test/Build Signals
Expected build signals are `cs_dsp.o` when `CONFIG_FW_CS_DSP` is enabled, utility objects when `CONFIG_FW_CS_DSP_KUNIT_TEST_UTILS` is enabled, and KUnit test objects when `CONFIG_FW_CS_DSP_KUNIT_TEST` is enabled. `KUNIT_ALL_TESTS` should automatically enable the visible test option when dependencies are met.

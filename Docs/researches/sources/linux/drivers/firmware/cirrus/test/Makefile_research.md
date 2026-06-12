# Research: sources/linux/drivers/firmware/cirrus/test/Makefile

## Purpose
This Makefile defines the object composition for Cirrus `cs_dsp` KUnit test utilities and the actual KUnit test suite. It groups reusable mock builders/regmaps separately from the test cases.

## Important APIs/Data Structures
No runtime C APIs are defined here. Build aggregates are:
- `cs_dsp_test_utils-objs`: mock memory maps, mock bin builder, mock regmap, utility module, and mock WMFW builder.
- `cs_dsp_test-objs`: KUnit test cases for bin parsing, bin errors, callbacks, control parsing/cache/read-write, WMFW parsing, WMFW errors, and shared test harness.
- `obj-$(CONFIG_FW_CS_DSP_KUNIT_TEST_UTILS) += cs_dsp_test_utils.o`
- `obj-$(CONFIG_FW_CS_DSP_KUNIT_TEST) += cs_dsp_test.o`

## Control Flow
Kbuild links the listed utility object files into `cs_dsp_test_utils.o` when the utility symbol is enabled. It links the listed test object files into `cs_dsp_test.o` when the KUnit test symbol is enabled.

## Dependencies
The object lists depend on Kconfig symbols from `sources/linux/drivers/firmware/cirrus/Kconfig`. The C files themselves depend on KUnit, regmap, firmware structures, and the `FW_CS_DSP` namespace.

## Integration Points
The utility aggregate exports namespace symbols used by the KUnit test aggregate. The parent Cirrus Makefile always descends into this directory, so these rules decide whether test code participates in a given build.

## Risks
The utility/test split must stay aligned: adding a helper without listing it in `cs_dsp_test_utils-objs` will cause unresolved symbols, while adding a test file without listing it in `cs_dsp_test-objs` silently omits coverage. The aggregate object names must match Kconfig expectations.

## Test/Build Signals
Enabling `CONFIG_FW_CS_DSP_KUNIT_TEST_UTILS` should build `cs_dsp_test_utils.o` from five mock/helper files. Enabling `CONFIG_FW_CS_DSP_KUNIT_TEST` should build `cs_dsp_test.o` from the listed test cases and select the utilities through Kconfig.

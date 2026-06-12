# Research: sources/linux/drivers/iio/test/Makefile

## Purpose
This Makefile builds IIO KUnit test objects selected by the test Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_IIO_RESCALE_KUNIT_TEST) += iio-test-rescale.o`
- `obj-$(CONFIG_IIO_FORMAT_KUNIT_TEST) += iio-test-format.o`
- `obj-$(CONFIG_IIO_GTS_KUNIT_TEST) += iio-test-gts.o`
- `obj-$(CONFIG_IIO_MULTIPLY_KUNIT_TEST) += iio-test-multiply.o`
- `CFLAGS_iio-test-format.o += $(DISABLE_STRUCTLEAK_PLUGIN)` disables structleak instrumentation for formatting tests.

## Control Flow
There is no runtime control flow. Kbuild expands the selected `obj-*` entries into built-in or module test objects based on configuration.

## Dependencies
This file depends on the Kconfig symbols declared in the same directory. The object files depend on KUnit and their respective IIO helper APIs.

## Integration Points
It is the build bridge between Kconfig choices and KUnit test suites registered in the C files. The per-object CFLAGS line is an integration point with compiler plugin behavior.

## Risks
The comment asks to keep entries alphabetically ordered, but the object order is rescale, format, GTS, multiply. New tests could duplicate that inconsistency. If test names change without matching Kconfig symbols, KUnit coverage silently disappears.

## Test/Build Signals
Useful signals are successful `make` or KUnit builds with each `CONFIG_IIO_*_KUNIT_TEST` enabled, and confirmation that `iio-test-format.o` still compiles with structleak disabled.

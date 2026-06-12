# Research: sources/linux/drivers/input/tests/Makefile

## Purpose

This Makefile connects the input subsystem KUnit test object to the kernel build. It is the build glue for `input_test.c`.

## Important APIs/Data Structures

The only Kbuild assignment is `obj-$(CONFIG_INPUT_KUNIT_TEST) += input_test.o`.

## Control Flow

There is no runtime control flow in this file. Kbuild compiles and links `input_test.o` when `CONFIG_INPUT_KUNIT_TEST` is enabled.

## Dependencies

The file depends on the Kbuild system and the `CONFIG_INPUT_KUNIT_TEST` symbol defined elsewhere in the input subsystem configuration.

## Integration Points

It integrates with KUnit by building the test object that registers the `input_core` KUnit suite. Parent Makefiles include this directory as part of the input subsystem build.

## Risks

The primary risk is drift between the config symbol and test source filename. If the symbol changes or the object is renamed, KUnit coverage for the input core would silently disappear or fail to build.

## Test/Build Signals

Build validation is enabling `CONFIG_INPUT_KUNIT_TEST` and confirming `input_test.o` is built. Runtime validation is the appearance and execution of the `input_core` KUnit suite.

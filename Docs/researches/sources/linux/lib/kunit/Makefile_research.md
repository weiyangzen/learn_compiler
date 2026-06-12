# Research: sources/linux/lib/kunit/Makefile

## Purpose
This Makefile maps KUnit configuration symbols to framework objects, debugfs support, always-built hooks, and KUnit self/example test objects.

## Important APIs and Data Structures
- `obj-$(CONFIG_KUNIT) += kunit.o` builds the main KUnit library object.
- `kunit-objs` aggregates framework implementation objects such as `test.o`, `resource.o`, `assert.o`, `executor.o`, `attributes.o`, `device.o`, and `platform.o`.
- `debugfs.o` is included only when `CONFIG_KUNIT_DEBUGFS=y`.
- `hooks.o` is built in when KUnit is enabled, even if KUnit itself is modular.
- Test objects include `kunit-test.o`, `platform-test.o`, `string-stream-test.o`, `assert_test.o`, and `kunit-example-test.o` under their config gates.

## Control Flow
Kbuild expands object lists according to config values. Built-in-only checks add `string-stream-test.o` and `assert_test.o` only when `CONFIG_KUNIT_TEST=y`, while other test objects follow tristate behavior.

## Dependencies
The file depends on Kbuild's `obj-*` and compound-object conventions and on Kconfig symbols from `sources/linux/lib/kunit/Kconfig`.

## Integration Points
The generated `kunit.o` compound object is the framework library consumed by test suites. The special hooks object integrates with `include/kunit/test-bug.h` behavior even when the rest of KUnit can be a module.

## Risks
Incorrect object gating can omit required runtime support or include tests in unintended builds. The built-in-only condition for some self-tests means modular KUnit testing may not cover those files.

## Test/Build Signals
The build output should show `kunit.o` containing the listed objects when `CONFIG_KUNIT` is enabled. Enabling `CONFIG_KUNIT_TEST` and `CONFIG_KUNIT_EXAMPLE_TEST` should produce the corresponding test objects.

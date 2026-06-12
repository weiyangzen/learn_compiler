# Research: sources/linux/net/mac80211/tests/Makefile

## Purpose
This Makefile defines the mac80211 KUnit test module object composition and enables building it when `CONFIG_MAC80211_KUNIT_TEST` is selected.

## Important APIs/data structures
- `mac80211-tests-y` lists object files linked into the composite `mac80211-tests.o` module: `module.o`, `util.o`, `elems.o`, `mfp.o`, `tpe.o`, `chan-mode.o`, and `s1g_tim.o`.
- `obj-$(CONFIG_MAC80211_KUNIT_TEST) += mac80211-tests.o` connects the composite test object to Kbuild configuration.

## Control flow
Kbuild accumulates the listed `mac80211-tests-y` objects into `mac80211-tests.o`. When `CONFIG_MAC80211_KUNIT_TEST=y` or `m`, the object is built into the kernel or as a module, allowing the suites declared by individual test files to register through KUnit.

## Dependencies
The Makefile depends on kernel Kbuild conventions, the `CONFIG_MAC80211_KUNIT_TEST` config symbol, and the presence of each listed source file in the same test directory. Some objects, such as `util.o` and `tpe.o`, are not in this work item but are part of the same composite target.

## Integration points
This file is the build integration point for the listed KUnit suites: element parsing, MFP acceptance, channel-mode determination, S1G TIM decoding, and module metadata. It ties tests to mac80211 exported-for-KUnit symbols through the individual source files.

## Risks
Adding or removing a test source requires updating `mac80211-tests-y`; otherwise the suite will not build or stale entries will break compilation. All objects share one module, so missing helper dependencies can break the entire mac80211 KUnit test target.

## Test/build signals
The direct build signal is whether `make ... CONFIG_MAC80211_KUNIT_TEST=y` can compile and link `mac80211-tests.o`. Runtime KUnit output should show the suites registered by the linked objects.

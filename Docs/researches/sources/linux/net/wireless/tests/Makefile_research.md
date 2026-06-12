# Research: sources/linux/net/wireless/tests/Makefile

## Purpose
This Makefile defines the cfg80211 KUnit test module composition for wireless tests under `net/wireless/tests`.

## Important APIs/Data Structures
- `cfg80211-tests-y` aggregates object files: `module.o`, `fragmentation.o`, `scan.o`, `util.o`, and `chan.o`.
- `obj-$(CONFIG_CFG80211_KUNIT_TEST) += cfg80211-tests.o` builds the aggregate module only when the cfg80211 KUnit test config is enabled.

## Control Flow
- There is no runtime flow. Kbuild expands the object list into one test module at build time.

## Dependencies
- Depends on Kbuild conventions for composite objects and the `CONFIG_CFG80211_KUNIT_TEST` configuration symbol.
- The listed objects correspond to the assigned test source files and rely on KUnit plus cfg80211 exported-for-testing symbols.

## Integration Points
- Integrates the local KUnit suites into kernel test builds.
- `module.o` provides module metadata; the other objects register suites through `kunit_test_suite()`.

## Risks
- Missing an object here silently excludes its KUnit suite from the cfg80211 test module.
- Adding tests that require exported-for-KUnit symbols also requires corresponding namespace imports in test sources.

## Test/Build Signals
- `CONFIG_CFG80211_KUNIT_TEST=y/m` should produce `cfg80211-tests.o`.
- Successful build implies all listed test source files compile together with cfg80211 and KUnit dependencies.

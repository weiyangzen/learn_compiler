# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tests/Makefile

## Purpose
This Kbuild file defines the `iwlmld-tests` KUnit module for MLD-specific tests and selects the object files that compose it.

## Important APIs/Data Structures
The key build variables are `iwlmld-tests-y`, `ccflags-y`, and `obj-$(CONFIG_IWLWIFI_KUNIT_TESTS)`. The module includes `module.o`, `hcmd.o`, `utils.o`, `link.o`, `rx.o`, `agg.o`, and `link-selection.o`.

## Control Flow
When `CONFIG_IWLWIFI_KUNIT_TESTS` is enabled, Kbuild compiles the listed objects into `iwlmld-tests.o`. The include path is extended with `-I$(src)/../` so tests can include MLD implementation headers from the parent directory.

## Dependencies
It depends on kernel KUnit build infrastructure, the parent MLD include tree, and exported/test-visible symbols from the iwlwifi driver.

## Integration Points
This file is the build integration point for all listed MLD KUnit tests. `tests/module.c` supplies module metadata, while other objects register KUnit suites.

## Risks
Adding a test source without updating `iwlmld-tests-y` silently omits it from the test module. The relative include path assumes tests remain one directory below the MLD sources.

## Test/Build Signals
The main signal is a successful `CONFIG_IWLWIFI_KUNIT_TESTS` build that produces the `iwlmld-tests` module and registers its KUnit suites.

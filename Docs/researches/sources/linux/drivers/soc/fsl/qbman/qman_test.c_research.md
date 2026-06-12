# Research: sources/linux/drivers/soc/fsl/qbman/qman_test.c

## Purpose
This file is the QMan test module entry point. It conditionally runs the stash and API tests based on configuration symbols and reports module metadata.

## Important APIs/Data Structures
The file defines `test_init()` and `test_exit()`, registers them through `module_init()` and `module_exit()`, and includes `qman_test.h` for `qman_test_stash()` and `qman_test_api()` declarations. Module metadata identifies the test as dual BSD/GPL and describes it as QMan testing.

## Control Flow
On module initialization, `test_init()` runs a single loop. If `CONFIG_FSL_QMAN_TEST_STASH` is enabled, it calls `qman_test_stash()` first and stops on error. If `CONFIG_FSL_QMAN_TEST_API` is enabled, it calls `qman_test_api()` next and stops on error. `test_exit()` intentionally performs no cleanup because the individual tests clean up their own resources before returning.

## Dependencies
The file depends on the QMan test implementations and their configuration symbols. It also depends on the broader QMan portal stack being initialized before the module is loaded, because both tests rely on functioning QMan portals and allocator state.

## Integration Points
This module is the integration harness for `qman_test_api.c` and `qman_test_stash.c`. It is selected through build configuration rather than by runtime parameters.

## Risks
Only one test iteration is performed because `loop` is initialized to one. Failures trigger warning paths inside the test bodies, but this wrapper only propagates the returned error. If both tests are enabled, stash failures prevent API test execution, which can hide independent API regressions.

## Test/Build Signals
A successful run returns zero from module init and logs each enabled test's start and finish messages. Build signals are tied to the two config flags: if neither is enabled, the module loads and exits without exercising behavior.

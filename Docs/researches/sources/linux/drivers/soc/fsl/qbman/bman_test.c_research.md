# Research: sources/linux/drivers/soc/fsl/qbman/bman_test.c

## Purpose
Defines the BMan self-test module entry points and dispatches optional high-level API testing.

## Important APIs/Data Structures
`test_init()` calls `bman_test_api()` when `CONFIG_FSL_BMAN_TEST_API` is enabled. Module metadata identifies the BMan testing module.

## Control Flow
On module load, the init function runs the API test loop once when configured. The exit function is empty.

## Dependencies
Depends on `bman_test.h` and the BMan API test implementation when selected.

## Integration Points
Built as part of the `bman-test` module by the QBMan Makefile. It provides a simple module-load trigger for BMan validation.

## Risks
Loading this module performs hardware/API tests immediately. Failure paths in the API test warn/log rather than returning a failing module init status.

## Test/Build Signals
With `FSL_BMAN_TEST_API`, loading `bman-test` should log the start and end of `bman_test_api()`.

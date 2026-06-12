# Research: sources/linux/tools/net/ynl/tests/devlink.sh

## Purpose

`devlink.sh` is the shell wrapper that prepares a netdevsim environment and executes the compiled `devlink` YNL selftest.

## Important APIs and Data Structures

The wrapper sources `ynl_nsim_lib.sh`, calls `nsim_setup`, and then runs the `devlink` binary located beside the script.

## Control Flow

Execution is linear: resolve the script directory, source shared setup, create/configure the simulated network device, then run the C test.

## Dependencies

It depends on Bash, `realpath`, the shared `ynl_nsim_lib.sh`, the compiled `devlink` binary, and kernel/user-space support required by the shared setup.

## Integration Points

The tests Makefile lists this file in `TEST_PROGS`, and kselftest runs it as the entry point for devlink coverage.

## Risks

Failure or skip behavior is delegated to `nsim_setup`. If the compiled binary is missing or not executable, the wrapper fails after setup.

## Test and Build Signals

Good signals are successful netdevsim setup, execution of the sibling `devlink` binary, and the binary returning kselftest pass or skip status.

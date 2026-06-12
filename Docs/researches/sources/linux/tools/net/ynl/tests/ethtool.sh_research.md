# Research: sources/linux/tools/net/ynl/tests/ethtool.sh

## Purpose

`ethtool.sh` prepares shared netdevsim state and runs the compiled ethtool C selftest.

## Important APIs and Data Structures

It uses `ynl_nsim_lib.sh` and its `nsim_setup` function. The only executed test program is the sibling `ethtool` binary.

## Control Flow

The wrapper resolves its own directory, sources the shared netdevsim library, calls `nsim_setup`, and executes `./ethtool` from the same directory.

## Dependencies

Dependencies are Bash, `realpath`, the shared setup script, a built `ethtool` binary, netdevsim support, and the commands used by shared setup.

## Integration Points

It is listed in `TEST_PROGS` and becomes the kselftest entry point for `ethtool.c`.

## Risks

The wrapper itself has no cleanup logic; cleanup is registered by the shared setup script. Build or install path mistakes show up as missing binary failures.

## Test and Build Signals

Good signals are setup success, execution of the compiled test, and kselftest pass or skip status from the child process.

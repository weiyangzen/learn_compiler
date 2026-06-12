# Research: sources/linux/tools/net/ynl/tests/rt-route.sh

## Purpose

`rt-route.sh` prepares netdevsim networking state and runs the compiled rt-route YNL selftest.

## Important APIs and Data Structures

It uses the shared `ynl_nsim_lib.sh` helper and the sibling `rt-route` binary.

## Control Flow

The script sources the helper, calls `nsim_setup`, then executes `rt-route`. Connected route creation is an effect of the address configuration inside shared setup.

## Dependencies

Dependencies are Bash, `realpath`, the shared setup script, netdevsim, `ip`, and a compiled `rt-route` executable.

## Integration Points

The Makefile lists this wrapper in `TEST_PROGS`. The C test depends on the wrapper-provided `192.168.1.1/24` and `2001:db8::1/64` addresses.

## Risks

If setup fails after partial device creation, cleanup must be handled by the helper trap. If address configuration changes, route expectations in `rt-route.c` can become stale.

## Test and Build Signals

Good signals are successful setup and a passing `rt-route` kselftest result.

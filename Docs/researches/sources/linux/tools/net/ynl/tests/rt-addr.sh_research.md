# Research: sources/linux/tools/net/ynl/tests/rt-addr.sh

## Purpose

`rt-addr.sh` prepares a simulated network device with addresses and runs the compiled rt-addr selftest.

## Important APIs and Data Structures

It sources `ynl_nsim_lib.sh`, calls `nsim_setup`, and executes the sibling `rt-addr` binary.

## Control Flow

The script resolves its directory, loads the shared helper, performs setup, and runs the binary. Address assignment is handled in the shared setup.

## Dependencies

It depends on Bash, the shared setup script, netdevsim support, `ip`, and a built `rt-addr` executable.

## Integration Points

It is listed in `TEST_PROGS`; `rt-addr.c` relies on this wrapper to configure the expected IPv4 and IPv6 addresses.

## Risks

If setup changes address values, the C test expectations must change too. Missing netdevsim support leads to a skip from the helper.

## Test and Build Signals

Good signals are successful setup and a passing `rt-addr` kselftest result.

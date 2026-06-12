# Research: sources/linux/tools/testing/selftests/amd-pstate/basic.sh

## Purpose
Provides the basic amd-pstate kernel module selftest function sourced by the amd-pstate runner.

## Important APIs/Data Structures
Defines include guard `FILE_BASIC` and function `amd_pstate_basic()`.

## Control Flow
The function prints a banner, checks whether `amd-pstate-ut` can be modprobed in dry-run mode, then loads and removes it. Missing module skips; load failure fails.

## Dependencies
Depends on `/sbin/modprobe`, kselftest skip code variable `ksft_skip` from `run.sh`, and root/module permissions.

## Integration Points
Sourced by `run.sh` and invoked for `basic` or `all` modes.

## Risks
The include guard uses an unquoted variable test. Module side effects depend on the kernel test module implementation outside this file.

## Test/Build Signals
A pass prints `amd-pstate-basic: ok`; missing module exits with kselftest skip code.

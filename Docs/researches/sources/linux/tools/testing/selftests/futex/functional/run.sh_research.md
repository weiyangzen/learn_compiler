# Research: sources/linux/tools/testing/selftests/futex/functional/run.sh

## Purpose
Sequentially executes futex functional test binaries.

## Important APIs/Data Structures
Lists direct invocations for requeue PI, wait timeout/wouldblock, uninitialized heap, private mapped file, wait, requeue, waitv, private hash, and NUMA MPOL tests.

## Control Flow
Prints separators with `echo` and runs each binary in a fixed order.

## Dependencies
Requires all binaries to be built in the current directory.

## Integration Points
Called by the top-level futex `run.sh` and installed alongside functional binaries.

## Risks
Does not run `futex_numa` or `robust_list` despite building them. No `set -e`, so later tests may continue after earlier failures depending on shell behavior.

## Test/Build Signals
Output from each binary provides kselftest-style pass/fail details; aggregate script status may not fully summarize failures.

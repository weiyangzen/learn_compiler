# Research: sources/linux/tools/testing/selftests/net/rxtimestamp.sh

## Purpose
`rxtimestamp.sh` is a wrapper that runs the compiled `rxtimestamp` binary inside a fresh network namespace.

## Important APIs and Data Structures
The script has no local data structures. It delegates all arguments with `$@` to `./rxtimestamp` through `./in_netns.sh`.

## Control Flow
Execution is a single command: `./in_netns.sh ./rxtimestamp $@`. The wrapper inherits the binary's exit status.

## Dependencies
It depends on `bash`, `in_netns.sh`, and the local `rxtimestamp` executable. The wrapped binary depends on the kernel receive timestamp socket APIs.

## Integration Points
This file connects the timestamp C test with the network namespace helper used by other selftests, reducing dependency on host network state and permitting raw-socket oriented testing in a controlled namespace.

## Risks
Argument expansion is unquoted, so arguments containing whitespace would be split. Missing `in_netns.sh` or `rxtimestamp` surfaces as an execution failure rather than a kselftest skip.

## Test/Build Signals
The wrapper's signal is the wrapped test output and exit code. A successful run normally ends with `PASSED.` from `rxtimestamp`.

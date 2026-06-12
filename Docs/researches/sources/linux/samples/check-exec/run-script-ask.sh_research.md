# Research: sources/linux/samples/check-exec/run-script-ask.sh

## Purpose
- Small wrapper script that adds the sample directory to `PATH` and executes `script-ask.inc` to demonstrate shebang-based interpreter discovery.

## Important APIs/Data Structures
- `DIR="$(dirname -- "$0")"` locates the script directory.
- `PATH="${PATH}:${DIR}"` makes the locally built `inc` interpreter discoverable by `/usr/bin/env inc`.
- `set -x` traces the final script invocation.

## Control Flow
- The script resolves its directory, extends PATH, enables shell tracing, and executes `script-ask.inc`.

## Dependencies
- Depends on POSIX `sh`, `dirname`, the adjacent `script-ask.inc`, and a built `inc` binary in the same directory.

## Integration Points
- Demonstrates how the check-exec `.inc` scripts are launched through a shebang in normal shell workflows.
- Used with `set-exec` policies to show how interactive input can be accepted or denied.

## Risks
- Appending to PATH can pick up another `inc` earlier in PATH if one exists.
- The script inherits stdin, so `script-ask.inc` may block waiting for user input.

## Test/Build Signals
- Success is traced execution of `script-ask.inc` and output from the interpreter.
- Failure appears as shell command-not-found, permission, or interpreter policy errors.

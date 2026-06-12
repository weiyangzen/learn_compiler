# Research: sources/linux/samples/check-exec/script-ask.inc

## Purpose
- Sample input script for the `inc` interpreter that asks for an initial number and then increments it.

## Important APIs/Data Structures
- Shebang `#!/usr/bin/env inc` selects the sample interpreter.
- `?` tells `inc` to read a number from stdin.
- `+` tells `inc` to increment and print the current number.

## Control Flow
- When executed, the interpreter ignores the shebang/comment line, prompts for a number, then prints the incremented result.

## Dependencies
- Depends on the `inc` binary being discoverable through PATH.
- Requires stdin that can provide a number for the `?` command.

## Integration Points
- Executed by `run-script-ask.sh` and useful for check-exec interactive-deny demonstrations.
- Uses the same command language implemented by `inc.c`.

## Risks
- The script blocks or warns if stdin does not provide a parseable integer.
- Securebits that deny interactive interpretation may prevent execution depending on how it is launched.

## Test/Build Signals
- Success is a prompt followed by one incremented number.
- Failure is an interpreter warning/error or execution-policy denial.

# Research: sources/linux/samples/check-exec/script-noexec.inc

## Purpose
- Minimal `.inc` script with the same interpreter command as the executable variant, intended for no-exec permission/policy demonstrations.

## Important APIs/Data Structures
- Shebang `#!/usr/bin/env inc` names the interpreter.
- `+` increments and prints the interpreter counter.

## Control Flow
- If the file is executed through an allowed path, the interpreter would skip the shebang and print one increment.
- In no-exec scenarios, the kernel or check-exec policy should reject execution before interpretation.

## Dependencies
- Depends on file mode setup outside the source content to make the no-exec case meaningful.
- Requires the `inc` interpreter for successful interpretation paths.

## Integration Points
- Pairs with `script-exec.inc` and `set-exec.c` in check-exec sample workflows.
- Used to show file-execution restriction behavior independent of script contents.

## Risks
- Because content matches the executable sample, the test only works if file permissions or invocation method differ as expected.

## Test/Build Signals
- Expected restricted-path signal is execution denial.
- If interpreted directly by `inc`, success would print `1`, indicating the no-exec path was bypassed.

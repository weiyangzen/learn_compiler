# Research: sources/linux/samples/check-exec/script-exec.inc

## Purpose
- Minimal executable `.inc` script that increments the default counter once, used for allowed executable-file policy checks.

## Important APIs/Data Structures
- Shebang `#!/usr/bin/env inc` selects the sample interpreter.
- `+` is the only interpreter command and increments the default zero counter to one.

## Control Flow
- The interpreter skips the shebang/comment line and executes the single increment command.

## Dependencies
- Depends on the `inc` interpreter and executable permissions when launched as a script.

## Integration Points
- Used with `inc.c` and `set-exec.c` to demonstrate script-file execution checks.
- Contrasts with `script-noexec.inc` when filesystem execute bits differ.

## Risks
- If execute permission or interpreter lookup is missing, the kernel or `/usr/bin/env` rejects execution before sample policy is exercised.

## Test/Build Signals
- Success prints `1`.
- Policy or permission failure exits non-zero before or during interpreter execution.

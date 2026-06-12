# Research: sources/linux/tools/testing/shared/linux/bug.h

## Purpose
Adapts kernel bug/assertion helpers for userspace shared tests.

## Important APIs/Data Structures
Includes `stdio.h` and `asm/bug.h`, making BUG/WARN-style macros available through local architecture shims.

## Control Flow
Consumers include this header and expand bug macros during normal test execution.

## Dependencies
Depends on an `asm/bug.h` shim and standard I/O for diagnostic output.

## Integration Points
Feeds shared kernel headers that expect `<linux/bug.h>`.

## Risks
Userspace behavior of BUG/WARN may differ from kernel traps; diagnostics must remain useful without kernel logging.

## Test/Build Signals
Compilation of shared tests using BUG/WARN macros validates the shim.

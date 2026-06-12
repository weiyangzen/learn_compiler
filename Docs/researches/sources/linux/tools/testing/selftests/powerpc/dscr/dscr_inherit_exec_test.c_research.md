# Research: sources/linux/tools/testing/selftests/powerpc/dscr/dscr_inherit_exec_test.c

## Purpose
Checks DSCR inheritance across `fork` and `exec` by re-executing the test binary with parent DSCR context.

## Important APIs/Data Structures
Uses global `prog`, helper `do_exec`, test function `dscr_inherit_exec`, and `main` to distinguish parent and exec-child paths.

## Control Flow
The parent sets DSCR values, forks, and the child execs the same program to verify inherited DSCR state after image replacement; wait status determines success.

## Dependencies
Depends on `dscr.h`, fork/exec/wait, command-line argument handling, and the PowerPC harness.

## Integration Points
Complements non-exec inheritance testing by covering the kernel exec path.

## Risks
Executable path resolution and argument protocol must stay consistent. DSCR inheritance policy may differ between explicit and default values.

## Test/Build Signals
Pass is harness success after child exec reports expected DSCR. Failures indicate lost state or child exit errors.

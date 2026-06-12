# Research: sources/linux/drivers/misc/lkdtm/rodata.c

## Purpose
This small file provides a callable symbol intended to live in kernel read-only text/rodata contexts for LKDTM permission testing.

## Important APIs/Data Structures
It defines `lkdtm_rodata_do_nothing()`, a no-op function declared specially in `lkdtm.h`. The implementation has no local data structures.

## Control Flow
The function simply returns. Its value is not in its behavior but in its address and section placement, which `perms.c` uses when attempting execution from protected locations.

## Dependencies
It depends only on the LKDTM header for declaration consistency and on normal kernel build/link placement.

## Integration Points
`perms.c` calls `dereference_function_descriptor(lkdtm_rodata_do_nothing)` in the `EXEC_RODATA` test. Keeping this symbol separate helps the permissions category target a stable function associated with read-only execution tests.

## Risks
There is little logic risk in this file. The relevant risk is build/link placement changing in a way that weakens the intended permission test or architecture-specific function descriptor behavior.

## Test/Build Signals
A successful build proves the symbol matches the declaration. Runtime signals come from the `EXEC_RODATA` LKDTM test in `perms.c`, not from this function itself.

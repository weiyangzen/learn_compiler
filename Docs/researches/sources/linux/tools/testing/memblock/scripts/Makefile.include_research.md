# Research: sources/linux/tools/testing/memblock/scripts/Makefile.include

## Purpose
Processes user-provided make variables for the memblock simulator build.

## Important APIs/data structures
Recognizes `NUMA=1`, `32BIT_PHYS_ADDR_T=1`, and `MEMBLOCK_DEBUG=1`, appending corresponding `CFLAGS` and `LDFLAGS`.

## Control flow
Make conditionals add `CONFIG_NUMA` and `CONFIG_NODES_SHIFT=4`, 32-bit build flags plus removal of `CONFIG_PHYS_ADDR_T_64BIT`, or `MEMBLOCK_DEBUG`.

## Dependencies
Depends on GNU make conditionals and variables imported from the parent Makefile.

## Integration points
Included by `tools/testing/memblock/Makefile` after base flags are set. It changes how production `memblock.c` and tests are compiled.

## Risks
`32BIT_PHYS_ADDR_T=1` assumes 32-bit compiler and sanitizer libraries. NUMA simulation only defines config macros; full NUMA behavior still depends on simulator support code.

## Test/build signals
Signals are successful builds with `make NUMA=1`, `make 32BIT_PHYS_ADDR_T=1`, and `make MEMBLOCK_DEBUG=1`.

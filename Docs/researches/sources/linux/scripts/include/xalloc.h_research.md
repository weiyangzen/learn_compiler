# Research: sources/linux/scripts/include/xalloc.h

## Purpose
This header provides fail-fast allocation wrappers for host-side C utilities, reducing repetitive allocation error handling in scripts.

## Important APIs/Data Structures
Functions are `xmalloc()`, `xcalloc()`, `xrealloc()`, `xstrdup()`, and `xstrndup()`. Each returns the allocated pointer or exits the process with status 1 on allocation failure.

## Control Flow
Each wrapper calls the corresponding libc allocation function, checks for a null result, exits on failure, and returns the pointer otherwise.

## Dependencies
It includes `<stdlib.h>` and `<string.h>`. `xstrdup()` and `xstrndup()` require host libc support for those functions.

## Integration Points
`kallsyms.c` includes this header for dynamic symbol tables and buffers. Other host tools can use it when allocation failure should abort the utility.

## Risks
The wrappers do not print diagnostics, so allocation failures can be terse. `xrealloc(ptr, 0)` behavior depends on libc returning null and would exit. The fail-fast policy is inappropriate where cleanup or recovery is required.

## Test/Build Signals
Signals are host tools compiling and simpler allocation paths with no unchecked null dereferences in normal operation.

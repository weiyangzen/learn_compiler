# Research: sources/gcc/libiberty/xmalloc.c

## Purpose
Implements libiberty's fail-fast allocation policy: `xmalloc`, `xcalloc`, and `xrealloc` never return `NULL`, and failures terminate the process with a diagnostic.

## Important APIs/Data Structures
Exported APIs are `xmalloc_set_program_name`, `xmalloc_failed`, `xmalloc`, `xcalloc`, and `xrealloc`. Important local state is the static program-name string `name` and, when available, `first_break`, which tracks the initial `sbrk` position for reporting total allocated bytes.

## Control Flow
`xmalloc_set_program_name` stores the name and records the initial program break if `sbrk` exists. `xmalloc`, `xcalloc`, and `xrealloc` normalize zero-size requests to at least one byte, delegate to the underlying allocator, and call `xmalloc_failed` if allocation returns null. `xmalloc_failed` prints an out-of-memory message, optionally including an approximate total allocated byte count from `sbrk`, and then calls `xexit(1)`.

## Dependencies
Includes `config.h`, `ansidecl.h`, `libiberty.h`, `environ.h`, `stdio.h`, `stddef.h`, and either normal stdlib/unistd declarations or manual allocator declarations depending on host feature probes.

## Integration Points
This module underpins many other libiberty convenience layers, including `xvasprintf`, `xmemdup`, `xstrdup`, `xstrndup`, and the AA-tree custom `operator new` in `libitm/aatree.h`. It also relies on `xexit` for process termination and can cooperate with `xatexit`.

## Risks
The fail-fast policy is intentional but unsuitable for recovery-oriented callers. `xcalloc` multiplies `nelem * elsize` without overflow checking before passing the size to `xmalloc_failed` for reporting, which mirrors old-school allocator wrappers but can misreport on overflowed products. `sbrk`-based allocation totals are approximate and nonportable.

## Test/Build Signals
There is no direct testsuite file in the provided list. The strongest indirect signals are the number of other files in this work item that call `xmalloc` or `XNEWVEC`.

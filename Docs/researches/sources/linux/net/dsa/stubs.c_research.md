# Research: sources/linux/net/dsa/stubs.c

## Purpose
This file provides a built-in exported pointer through which core networking code can call selected DSA functionality even when DSA itself is modular.

## Important APIs and Data Structures
The only object is `const struct dsa_stubs *dsa_stubs`, exported with `EXPORT_SYMBOL_GPL`. The actual table is assigned by DSA module initialization in `dsa.c`.

## Control Flow
There is no local control flow. At runtime, `dsa.c` sets `dsa_stubs` to a static table during module init and clears it during module exit.

## Dependencies
The file depends on `<net/dsa_stubs.h>` for the table type. The Makefile builds it into `obj-y` whenever DSA is configured so built-in code can resolve the symbol.

## Integration Points
`dsa.c` publishes the implementation table. Core network code can test and call through `dsa_stubs` without directly linking against modular DSA code.

## Risks
Callers must handle `dsa_stubs == NULL` when DSA is not loaded. The table lifetime must be cleared before DSA code disappears to avoid stale function pointers.

## Test and Build Signals
Build signals include `stubs.o` built when `CONFIG_NET_DSA` is set. Runtime signals include non-NULL stubs after DSA init and NULL after cleanup.

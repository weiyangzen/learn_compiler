# Research: sources/linux/arch/s390/include/asm/maccess.h

## Purpose
Declares helpers for copying from “real” memory addresses, primarily for crash dump and old-memory access use cases where normal virtual mappings are not sufficient.

## Important APIs/data structures
Exports `memcpy_real_iter()`, `memcpy_real()`, and under `CONFIG_CRASH_DUMP`, `copy_oldmem_kernel()`. It also exposes the support symbols `__memcpy_real_area` and `memcpy_real_ptep`, plus constants `MEMCPY_REAL_SIZE` and `MEMCPY_REAL_MASK`.

## Control flow
This header only declares the interface. The naming suggests an implementation that maps windows of real memory and copies either into a plain buffer or an `iov_iter`.

## Dependencies
Depends on MM page types (`pte_t`) and `struct iov_iter` from the wider include graph.

## Integration points
Used by crash dump infrastructure and any s390 code that needs to read historical or physical memory independently of the current virtual map.

## Risks
Real-memory copying crosses normal MM safety boundaries, so callers must get alignment, windowing, and address trust correct. These routines are likely used in failure-handling paths where further faults are expensive.

## Test/build signals
Signals come from crash-dump and oldmem access paths functioning correctly. Build-time validation is mostly symbol resolution because the complex behavior sits in the implementation.

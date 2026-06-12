# Research: sources/linux/arch/arm/kernel/crash_dump.c

## Purpose
Implements the ARM helper used by crash dump infrastructure to copy pages from the previous kernel’s memory image.

## Important APIs/Data Structures
Exports `copy_oldmem_page(struct iov_iter *iter, unsigned long pfn, size_t csize, unsigned long offset)`. Uses `ioremap()`, `iounmap()`, `__pfn_to_phys()`, and `copy_to_iter()`.

## Control Flow
The function exits immediately for zero-length requests, maps the target old-memory page, copies the requested byte range into the caller’s iterator, unmaps the temporary mapping, and returns either copied size or `-ENOMEM`.

## Dependencies
Depends on generic crash dump interfaces, MMIO mapping helpers, and iterator-based userspace/kernel buffer copy APIs.

## Integration Points
Serves `/proc/vmcore`-style readers and any crash dump path that needs architecture-specific access to old physical memory after a kdump boot.

## Risks
The implementation maps one page at a time and trusts caller-provided `offset`/`csize` to stay within page bounds. Failures here directly affect crash dump completeness.

## Test/Build Signals
There are no explicit self-tests in the file. Functional signal is successful vmcore extraction after a crash; `-ENOMEM` is the main error path.

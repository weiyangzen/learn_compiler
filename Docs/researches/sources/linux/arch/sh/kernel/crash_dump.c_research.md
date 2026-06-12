# Research: sources/linux/arch/sh/kernel/crash_dump.c

## Purpose
Implements the SH crash dump old-memory reader. It maps a crashed kernel page frame and copies its contents into an iov_iter for vmcore or related readers.

## Important APIs/Data Structures
- Key functions: `copy_oldmem_page()`

## Control Flow
copy_oldmem_page() returns early on zero-length requests, ioremaps the requested PFN, copies at the requested offset into the iterator, then unmaps and returns the number of bytes copied.

## Dependencies
- Included headers indicate dependencies on `linux/errno.h`, `linux/crash_dump.h`, `linux/io.h`, `linux/uio.h`, `linux/uaccess.h`.

## Integration Points
Hooks into the generic crash_dump infrastructure via the architecture-specific copy_oldmem_page() symbol. It relies on the iomap API plus copy_to_iter() rather than normal direct memory access because the old kernel image may only be safely accessible through MMIO-style mapping.

## Risks
The routine assumes PAGE_SIZE mapping granularity and does minimal validation beyond the size check. A bad PFN from higher layers or a stale offset policy will surface as a failed mapping or partial copy, so correctness depends heavily on the generic crash dump framework.

## Test/Build Signals
- Build signal is straightforward linkage against crash_dump and iov_iter APIs. Runtime signal is the ability to extract preserved crash pages without faults or truncated reads after a kdump-style reboot.

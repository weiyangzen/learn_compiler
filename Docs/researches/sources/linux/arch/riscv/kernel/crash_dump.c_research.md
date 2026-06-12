# Research: sources/linux/arch/riscv/kernel/crash_dump.c

## Purpose
Implements copying of old kernel memory pages for crash dump readers on RISC-V.

## Important APIs/Data Structures
- `copy_oldmem_page(struct iov_iter *iter, unsigned long pfn, size_t csize, unsigned long offset)`.
- Uses `memremap()`, `memunmap()`, and `copy_to_iter()`.

## Control Flow
If the requested copy size is zero, the function returns immediately. Otherwise it maps the physical page backing the PFN with write-back caching, copies the requested byte range starting at `offset` into the provided iterator, unmaps the page, and returns the copied byte count or `-ENOMEM` if mapping failed.

## Dependencies
Depends on generic crash dump interfaces, `io.h` page mapping helpers, and iterator-based userspace copy support.

## Integration Points
Used by the crash dump infrastructure to expose preserved physical memory from the crashed kernel to `/proc/vmcore` or equivalent consumers.

## Risks
- Assumes single-page access; caller must keep `offset` and `csize` within page bounds.
- Returns partial byte counts from `copy_to_iter()`, so callers must handle short copies correctly.

## Test/Build Signals
- Runtime validation comes from successful vmcore reads after crash capture.
- Build signal is its inclusion under crash dump support rather than normal fast paths.

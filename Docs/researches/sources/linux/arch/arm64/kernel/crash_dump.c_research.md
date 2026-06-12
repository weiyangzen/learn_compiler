# Research: sources/linux/arch/arm64/kernel/crash_dump.c

## Purpose
This file provides the arm64-specific read helpers used by kdump and crash dump code to access the old kernel's memory and ELF core header after a kexec crash transition.

## Important APIs and Data Structures
- `copy_oldmem_page(struct iov_iter *iter, unsigned long pfn, size_t csize, unsigned long offset)`: maps one physical page from the crashed kernel and copies a byte range into an iterator.
- `elfcorehdr_read(char *buf, size_t count, u64 *ppos)`: reads the in-memory ELF core header directly from the crash kernel's address space.
- Uses `iov_iter` for generic sink handling, and physical-memory helpers such as `__pfn_to_phys()`, `memremap()`, and `phys_to_virt()`.

## Control Flow
`copy_oldmem_page()` is the main data path for page reads. It short-circuits zero-length requests, maps the source page as write-back memory, copies `csize` bytes starting at `offset` into the destination iterator, unmaps the page, and returns the number of bytes copied or `-ENOMEM` on mapping failure.

`elfcorehdr_read()` is simpler: it treats `*ppos` as a physical address that is already directly accessible in the crash kernel mapping, copies `count` bytes into the caller buffer, advances `*ppos`, and returns the byte count.

## Dependencies
- Generic crash dump interfaces from `linux/crash_dump.h`.
- Memory mapping helpers from `linux/io.h` and arm64 physical memory translation macros.
- Iterator copy support from `linux/uio.h`.

## Integration Points
- Called by generic kdump/crash dump readers when exporting old memory through `/proc/vmcore` or related interfaces.
- Assumes the crash kernel still has valid access to the ELF core header placement and remappable physical pages from the old kernel.

## Risks
- `elfcorehdr_read()` does a direct `phys_to_virt()` copy with no local bounds or validity checks, so correctness depends on prior crash-kernel setup.
- `copy_oldmem_page()` only remaps one page and trusts the caller's `offset`/`csize` pairing; invalid ranges would be a caller bug.
- Mapping with `MEMREMAP_WB` is fast, but if platform memory attributes were wrong the dump reader could observe stale or inaccessible data.

## Test/Build Signals
- Minimal file with no conditionals or initcalls; behavior is exercised indirectly through kexec/kdump flows.
- Strongest runtime signal is whether `/proc/vmcore` reads succeed after a crash.
- Build dependencies are straightforward: crash dump support, MMIO remap support, and arm64 memory translation helpers.

# Research: sources/linux/arch/mips/kernel/crash_dump.c

## Purpose
Supplies the MIPS implementation of copying saved physical memory pages into the crash-dump readout path.

## Important APIs/Data Structures
The single important API is `copy_oldmem_page(struct iov_iter *iter, unsigned long pfn, size_t csize, unsigned long offset)`.

## Control Flow
The function returns early for zero length, maps the requested PFN into a temporary local mapping, copies the requested byte range into the provided `iov_iter`, unmaps the page, and returns the actual copied size.

## Dependencies
Depends on highmem/local kmap helpers, the crash-dump framework, and `iov_iter` copy helpers.

## Integration Points
Integrated into `/proc/vmcore` and other crash-dump readers that need architecture-specific access to saved old memory after a kexec crash boot.

## Risks
The implementation is small, but crash-dump correctness depends on mapping the right PFN and respecting offsets and lengths. Errors here produce corrupt vmcore output rather than obvious failures.

## Test/Build Signals
Build signal is inclusion under `CONFIG_CRASH_DUMP`. Runtime confidence comes from successful vmcore reads and usable postmortem analysis after kdump capture.

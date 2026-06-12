# Research: sources/linux/arch/x86/kernel/crash_dump_32.c

## Purpose
This file implements 32-bit old-memory page copying for kdump. It maps PFNs from the crashed kernel and copies requested byte ranges into the caller's iterator.

## Important APIs/data structures
- `is_crashed_pfn_valid()`: validates PFNs for non-PAE safety on 32-bit systems.
- `copy_oldmem_page()`: maps the requested PFN with `kmap_local_pfn()`, copies a page fragment to an `iov_iter`, and unmaps it.

## Control flow
- A zero-length copy returns immediately.
- On non-PAE builds the PFN is rejected if converting through a PTE would truncate high bits and alias unintended memory.
- Valid PFNs are locally mapped, copied via `copy_to_iter()`, then unmapped.

## Dependencies
- Highmem mapping helpers, crash-dump interfaces, and `iov_iter`.
- PTE conversion helpers for the non-PAE validation logic.

## Integration points
- Used by generic old-memory readers servicing `/proc/vmcore` and related kdump consumers on 32-bit x86.

## Risks
- The non-PAE guard is critical; without it a crash kernel booted from a PAE source kernel could read the wrong physical memory.
- The helper assumes page-granular access and caller-provided bounds.

## Test/build signals
- Behavior differs materially with `CONFIG_X86_PAE`.
- Runtime validation comes from successful vmcore reads on 32-bit crash kernels without aliasing or faults.

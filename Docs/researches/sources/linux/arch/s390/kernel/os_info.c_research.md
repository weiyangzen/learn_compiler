# Research: sources/linux/arch/s390/kernel/os_info.c

## Purpose
Maintains the page-aligned OS-info structure shared through lowcore, publishes crashkernel and image metadata into it, and restores selected entries from old memory during crash-dump boots.

## Important APIs/Data Structures
- Global `static struct os_info os_info __page_aligned_data`.
- Checksum/value helpers: `os_info_csum()`, `os_info_crashkernel_add()`, `os_info_entry_add_data()`, `os_info_entry_add_val()`.
- Initialization: `os_info_init()`.
- Crash-dump restoration: `os_info_old_init()`, `os_info_old_alloc()`, `os_info_old_entry()`.
- Key entry IDs include `OS_INFO_IDENTITY_BASE`, `OS_INFO_KASLR_OFFSET`, `OS_INFO_VMCOREINFO`, and `OS_INFO_REIPL_BLOCK`.

## Control Flow
- `os_info_init()` validates structure size, fills version/magic fields, records identity/KASLR/image metadata entries, computes the checksum, and stores the physical pointer in absolute lowcore.
- Entry update helpers always refresh the global structure checksum after modifying fields.
- On crash-dump kernels, `os_info_old_init()` lazily reads the old OS-info pointer from lowcore, copies the old page from oldmem, validates magic/checksum/version, and then selectively copies referenced payload entries such as VMCOREINFO and the prior reIPL block into new kernel memory.
- `os_info_old_entry()` exposes restored old-entry pointers and sizes to callers like `ipl.c`.

## Dependencies
- Depends on checksum helpers, absolute lowcore access, oldmem/crash dump infrastructure, physical memory info, section symbols, and IPL helpers.

## Integration Points
- `ipl.c` stores reIPL blocks here and later restores them from crash-kernel context.
- Crash dump setup and vmcoreinfo publishing rely on the entry-add helpers and old-entry retrieval path.
- Lowcore consumers use the pointer written by `os_info_init()` to find the structure physically.

## Risks
- This file encodes a persistent binary contract; checksum or layout mistakes can break crash-kernel handoff and firmware/debug consumers.
- Old-memory restoration is intentionally strict and will silently disable old OS-info use if any validation step fails.
- Because payload entries are copied by address and checksum, corrupted old memory can only be partially recovered.

## Test/Build Signals
- Runtime validation comes from correct crashkernel metadata, successful vmcoreinfo discovery, and crash-kernel reuse of old reIPL blocks.
- There are no local tests; the strongest signals are end-to-end crash dump flows and lowcore inspection.

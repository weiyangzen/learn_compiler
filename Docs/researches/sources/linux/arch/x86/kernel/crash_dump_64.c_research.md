# Research: sources/linux/arch/x86/kernel/crash_dump_64.c

## Purpose
This file implements 64-bit old-memory access for kdump, including encrypted-memory-aware mapping and direct `elfcorehdr` reads from the previous kernel's memory image.

## Important APIs/data structures
- `__copy_oldmem_page()`: internal helper that ioremaps a PFN as cacheable or encrypted and copies to an `iov_iter`.
- `copy_oldmem_page()` and `copy_oldmem_page_encrypted()`: plain and SME-aware wrappers.
- `elfcorehdr_read()`: kernel-buffer read path that forwards to `read_from_oldmem()` with the right encryption policy.

## Control flow
- A zero-byte request succeeds immediately.
- The helper maps one page at the PFN with `ioremap_cache()` or `ioremap_encrypted()`, copies the requested fragment, and unmaps it.
- `elfcorehdr_read()` wraps the target buffer in a kernel `iov_iter` and delegates to old-memory reading, selecting encrypted access when the confidential-computing platform requires it.

## Dependencies
- `linux/io.h` mapping helpers, crash-dump interfaces, `iov_iter`, and confidential-computing platform attribute checks.

## Integration points
- Supports `/proc/vmcore` and in-kernel ELF core-header access on 64-bit x86, including SME/SEV-style encrypted-memory environments.

## Risks
- Mapping old memory with the wrong encryption attribute yields unreadable or corrupted data.
- The helper maps one page at a time, so callers must handle larger reads correctly through iteration.

## Test/build signals
- Runtime validation includes successful vmcore and `elfcorehdr` access on both plain and encrypted guests.
- Behavior depends on `cc_platform_has(CC_ATTR_GUEST_MEM_ENCRYPT)` at runtime.

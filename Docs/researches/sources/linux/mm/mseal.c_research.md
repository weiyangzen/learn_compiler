# Research: sources/linux/mm/mseal.c

## Purpose

`mseal.c` implements the `mseal(2)` system call, which marks a contiguous mapped virtual-memory range as sealed. A sealed VMA range cannot later be changed by operations such as `munmap()`, `mremap()`, fixed-address replacement, `mprotect()`, pkey protection changes, or selected destructive advisory operations.

## Important APIs/Data Structures

- Syscall and wrapper: `SYSCALL_DEFINE3(mseal, ...)` and `do_mseal()`.
- Validation helper: `range_contains_unmapped()`.
- Application helper: `mseal_apply()`.
- VMA mutation helpers: `vma_modify_flags()`, `vma_start_write()`, `vma_set_flags()`, `vma_test()`, and `VMA_SEALED_BIT`.
- Iteration and locking use `VMA_ITERATOR`, `for_each_vma_range()`, `vma_iter_load()`, `vma_prev()`, and `mmap_write_lock_killable()`.

## Control Flow

`do_mseal()` rejects nonzero flags, strips pointer tags from `start`, requires page alignment, rounds `len_in` up to a page boundary, rejects length wraparound, and treats an empty range as success. It then takes the mmap write lock.

The first pass, `range_contains_unmapped()`, walks all VMAs intersecting `[start, end)` and verifies that the range starts inside a VMA, ends inside a VMA, and has no gaps between adjacent VMAs. Any unmapped portion causes `-ENOMEM`.

The second pass, `mseal_apply()`, walks the same range. For each unsealed VMA segment, it prepares a flag set with `VMA_SEALED_BIT`, calls `vma_modify_flags()` over the exact covered subrange, starts VMA write exclusion for the resulting VMA, and sets the sealed bit. Already sealed VMAs are no-ops. The mmap write lock is released before returning.

## Dependencies

This file depends on VMA iteration and modification helpers from MM core headers, `mmap_lock`, `vma_start_write()` from the mmap-lock path, tagged-address handling through `untagged_addr()`, syscall definitions, and local MM internals from `internal.h`.

## Integration Points

The seal bit is enforced by other MM paths, including `mprotect_fixup()` in `mprotect.c`, `check_prep_vma()` and fixed-destination unmap checks in `mremap.c`, and munmap/mmap-region internals outside this file. `mseal()` therefore acts as the entry point that installs a durable VMA metadata constraint consumed by mapping, remapping, protection, and advice code.

## Risks

- Sealing only mapped ranges is a deliberate semantic constraint; allowing gaps would let later mappings appear inside a range the caller believed was sealed.
- `vma_modify_flags()` can split or merge VMAs, so iterator and `prev` handling must stay consistent across the loop.
- There is no unseal operation, so accidental sealing is permanent for the lifetime of the mapping.
- Enforcement is distributed; adding new VMA-mutating operations requires checking `VMA_SEALED_BIT` in those paths.
- Zero-length calls succeed without checking whether `start` is mapped.

## Test/Build Signals

Runtime signals include `mseal()` rejecting nonzero flags, unaligned starts, rounded-length overflow, and ranges with holes; accepting repeated sealing of the same range; splitting VMAs when sealing a subrange; and subsequent `mprotect()`, `mremap()`, `munmap()`, or fixed replacement attempts failing with seal-related errors. Build coverage should include architectures with tagged user addresses and configurations where VMA splitting/merging debug checks are enabled.

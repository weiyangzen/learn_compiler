# Research: sources/linux/tools/testing/vma/shared.c

## Purpose
Implements shared VMA harness helpers for allocating, linking, resetting, and cleaning test VMAs and mm state.

## Important APIs/Data Structures
Defines `dummy_anon_vma`, `__current`, `alloc_vma()`, `detach_free_vma()`, `alloc_and_link_vma()`, `reset_dummy_anon_vma()`, `cleanup_mm()`, `vma_write_started()`, `__vma_set_dummy_anon_vma()`, `vma_set_dummy_anon_vma()`, `get_current()`, `rlimit()`, and `vma_set_range()`.

## Control Flow
Tests allocate VMAs, assign ranges/flags/anon-vma metadata, link them into an mm's VMA tree, run kernel VMA operations, then cleanup walks the iterator to detach and free every VMA.

## Dependencies
Depends on `shared.h`, maple tree/VMA iterator APIs, local duplicated MM structs, and libc allocation through shared shims.

## Integration Points
Provides the object lifecycle expected by included VMA tests and kernel VMA functions.

## Risks
Lifecycle helpers model only the fields needed by tests; missing initialization can create false failures when kernel VMA code begins using new fields.

## Test/Build Signals
VMA tests passing through allocation, merge, and cleanup paths validate these helpers.

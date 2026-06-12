# Research: sources/linux/tools/testing/selftests/bpf/bpf_arena_alloc.h

## Purpose
Provides a small BPF-arena page-fragment allocator for selftest BPF programs.

## Important APIs/data structures
Defines `bpf_alloc(size)` and `bpf_free(addr)` for BPF builds, backed by per-CPU `page_frag_cur_page` and `page_frag_cur_offset` arena globals. Uses `round_up`, `NR_CPUS`, and an object count stored at the end of each page.

## Control flow
Allocation rounds size to 8 bytes, rejects near-page-sized requests, refills the current CPU page with `bpf_arena_alloc_pages()` when needed, bumps a descending offset, increments the page object count, and returns an arena pointer. Free masks the address to the page base, decrements the count, and frees the page when the last object is gone.

## Dependencies
Includes `bpf_arena_common.h`, requires an arena map symbol named `arena` in BPF programs, and uses `bpf_get_smp_processor_id()`.

## Integration points
Used by arena data structures such as `bpf_arena_htab.h` for dynamic node allocation in BPF address space.

## Risks
The allocator is simple and lacks individual-object reuse before a page becomes empty. Per-CPU indexing depends on `sizeof(struct cpumask) * 8`. User-space builds receive NULL/no-op stubs.

## Test/build signals
BPF builds should compile with arena kfunc support; user-space inclusion should compile but cannot allocate.

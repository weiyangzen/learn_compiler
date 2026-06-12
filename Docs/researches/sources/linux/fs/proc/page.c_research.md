# Research: sources/linux/fs/proc/page.c

## Purpose
Implements physical-page inspection proc files: `/proc/kpagecount`, `/proc/kpageflags`, and, with memcg, `/proc/kpagecgroup`.

## Important APIs/data structures
`kpage_read()` is the shared aligned u64 array reader. `stable_page_flags()` translates internal folio/page state into exported `KPF_*` bits and is exported GPL. `get_kpage_count()` returns precise or average mapcount depending on config. `kpage*_proc_ops` register the read handlers.

## Control flow
Reads require file offset and count to be multiples of eight bytes. The code converts file position to PFN, limits reads to `get_max_dump_pfn()`, resolves each PFN with `pfn_to_online_page()`, emits the requested count, flags, or cgroup inode value, and advances the file position.

## Dependencies
Depends on page/folio snapshot helpers, sparsemem, memcg, KSM, hugetlb, THP, page idle, memory failure, kernel page flag definitions, and procfs.

## Integration points
Registered at `fs_initcall` as root proc files. External code can call `stable_page_flags()` for the same stable page flag encoding used by `/proc/kpageflags`.

## Risks
These files expose low-level physical memory metadata. Alignment and PFN bounds must be enforced to keep the u64-array ABI consistent. Flag translation must remain stable for userspace tools, even as internal folio flags evolve.

## Test/build signals
Build coverage should include memcg, sparsemem, page idle, memory failure, THP, hugetlb, and page-mapcount variants. Runtime signals include `-EINVAL` on unaligned reads, zeroes for offline holes, stable 8-byte entries, and correct optional `/proc/kpagecgroup` creation under `CONFIG_MEMCG`.

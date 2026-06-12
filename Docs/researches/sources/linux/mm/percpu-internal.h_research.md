# Research: sources/linux/mm/percpu-internal.h

## Purpose
`percpu-internal.h` defines shared internal metadata and statistics helpers for the dynamic percpu allocator. It is consumed by the main percpu allocator and by the vmalloc, contiguous-kmem, and debugfs stats backends.

## Important APIs and Data Structures
- `struct pcpu_block_md` stores bitmap block hints: scan, contiguous free range, edge free space, first free bit, and block size.
- `struct pcpuobj_ext` stores optional memcg and allocation profiling metadata per percpu object.
- `struct pcpu_chunk` represents a percpu allocation chunk with lists, allocation and boundary bitmaps, block metadata, base address, population state, offsets, and optional object extensions.
- Inline helpers convert pages to bitmap blocks/bits: `pcpu_chunk_nr_blocks()`, `pcpu_nr_pages_to_map_bits()`, and `pcpu_chunk_map_bits()`.
- Stats helpers are active under `CONFIG_PERCPU_STATS`.

## Control Flow
The header itself has no runtime loop, but it defines the invariants used by allocator control flow. Allocation/deallocation updates chunk and global stats under `pcpu_lock`. Chunk allocation/deallocation stats take the lock internally. When stats are disabled, the same helper names compile to empty inlines.

## Dependencies
The header depends on percpu core types, memcg state, optional memory allocation profiling codetags, spinlocks for stats, page size constants, and `PCPU_MIN_ALLOC_SIZE`/`PCPU_BITMAP_BLOCK_SIZE`.

## Integration Points
`percpu-vm.c`, `percpu-km.c`, and `percpu-stats.c` include or rely on these definitions. External globals such as `pcpu_chunk_lists`, `pcpu_first_chunk`, `pcpu_reserved_chunk`, and reclaim slots connect backend chunk lifecycle to the central allocator.

## Risks
The allocator relies on bitmap hint invariants, especially the relationship between scan and contiguous hints. Incorrect population or offset accounting in `pcpu_chunk` can corrupt reverse lookup and allocation decisions. Optional object extensions depend on config and memcg runtime state; users must check `need_pcpuobj_ext()`.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_MEMCG`, `CONFIG_MEM_ALLOC_PROFILING`, and `CONFIG_PERCPU_STATS` both on and off. Runtime signals appear through percpu allocation behavior, stats counters, and debugfs output when stats are enabled.

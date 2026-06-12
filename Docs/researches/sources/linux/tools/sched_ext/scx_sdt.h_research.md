# Research: sources/linux/tools/sched_ext/scx_sdt.h

## Purpose

`scx_sdt.h` defines the shared data layout for the `scx_sdt` sched_ext arena allocator. It is included by both BPF and userspace code so allocator structures, task IDs, and stats have consistent field offsets.

## Important APIs/Data Structures

`struct scx_alloc_stats` reports allocation counts, active allocation count, and arena page use. `struct sdt_pool` describes an arena slab, element size, maximum element count, and current index. `union sdt_id` combines a radix-tree index with a generation counter. `struct sdt_desc`, `struct sdt_data`, and `struct sdt_chunk` form descriptor, leaf-data, and intermediate-node layers. `struct scx_allocator` owns a pool and root descriptor. Under `__BPF__`, prototypes expose allocator and per-task data functions implemented by the BPF source.

## Control Flow

The header has no executable control flow. It establishes constants used by allocation code: three tree levels, 512 entries per chunk, bitmap size, and minimum element allocation granularity. BPF code uses these definitions to initialize pools, allocate/free slots, and map tasks to arena data.

## Dependencies

The header assumes kernel-style integer typedefs such as `__u64`, `__s32`, and `pid_t`. It conditionally defines `__arena` away outside BPF so userspace can parse the same structures.

## Integration Points

`scx_sdt.bpf.c` implements the declared allocator and task-data functions. `scx_sdt.c` includes the header before the generated skeleton and reads compatible stats. The definitions also document the BPF arena ABI for future sched_ext examples.

## Risks

Changing structure layout can break BPF/userspace skeleton expectations or verifier assumptions. `union sdt_id` generation IDs are only unique-ish, so wraparound remains a theoretical stale-ID risk. Macro fallbacks for `div_round_up` and `round_up` must not conflict with stronger definitions in other include contexts.

## Test/Build Signals

Compile success in both BPF and userspace contexts validates conditional `__arena` handling. Runtime allocator stats from `scx_sdt.c` verify that shared structures are readable from skeleton BSS. BPF verifier failures would signal layout or loop-bound issues in users of these constants.

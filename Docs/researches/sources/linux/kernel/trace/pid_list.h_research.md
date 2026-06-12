# Research: sources/linux/kernel/trace/pid_list.h

## Purpose

`pid_list.h` defines the internal sparse bitmap layout for tracing PID filters. It documents and declares a three-level tree that maps a 30-bit PID into two 8-bit upper indexes and one 14-bit lower bitmap index.

The header is private to tracing internals and is not meant to be included directly by general kernel code.

## Important APIs/Data Structures

- `UPPER_BITS`, `UPPER_MAX`, `UPPER1_SIZE`, `UPPER2_SIZE`: define the two 8-bit upper levels with 256 entries each.
- `LOWER_BITS`, `LOWER_MAX`, `LOWER_SIZE`: define the 14-bit lower level and its bitmap storage as `LOWER_MAX / BITS_PER_LONG` unsigned longs.
- `UPPER1_SHIFT`, `UPPER2_SHIFT`, `LOWER_MASK`, `UPPER_MASK`: bit extraction and composition constants for PID splitting and joining.
- `MAX_PID`: 30-bit maximum PID boundary, matching the comment's reference to `linux/thread.h`.
- `CHUNK_ALLOC`: initial number of upper and lower chunks to keep in cache.
- `CHUNK_REALLOC`: low-water mark that triggers cache refill.
- `union lower_chunk`: either a free-list `next` pointer or a lower PID bitmap.
- `union upper_chunk`: either a free-list `next` pointer or an array of lower chunk pointers.
- `struct trace_pid_list`: root structure containing the seqcount, raw spinlock, refill irq work, root upper pointer array, chunk free lists, and free-count accounting.

## Control Flow

This header has no executable control flow. Its layout controls the algorithms in `pid_list.c`: PIDs are split into upper1, upper2, and lower fields. The root `upper[upper1]` points to an `upper_chunk`; that chunk's `data[upper2]` points to a `lower_chunk`; the lower field indexes a bit in that lower chunk's bitmap.

The union definitions allow the same allocation type to be used both as an active tree node and as a cache/free-list node. When active, `data` is meaningful. When free, `next` chains chunks in `upper_list` or `lower_list`.

## Dependencies

The structures depend on kernel types that must be available to includers: `seqcount_raw_spinlock_t`, `raw_spinlock_t`, `struct irq_work`, `BITS_PER_LONG`, and bitmap-compatible unsigned long arrays.

The implementation assumes PIDs fit within 30 bits and that a lower chunk of 14 bits is acceptable memory cost, approximately 2 KiB on common architectures. Upper chunk pointer arrays are 256 pointers, approximately 1 KiB on 32-bit and 2 KiB on 64-bit.

## Integration Points

`pid_list.c` is the direct implementation consumer. Higher-level tracing code uses `struct trace_pid_list` through helper APIs rather than manipulating the structure directly.

The structure integrates with scheduler-sensitive tracing code by carrying both a raw spinlock and an irq-work refill mechanism. It also integrates with RCU-published tracing state: callers can publish pointers to `trace_pid_list` instances while the internal implementation handles local mutation serialization.

## Risks

Because this is an internal layout, direct external manipulation would bypass locking, seqcount, and cache accounting. The "Do not include this file directly" comment is important for avoiding that misuse.

The union reuse requires chunks to be zeroed before active use or carefully reset before reuse. Stale `data` pointers in returned chunks would corrupt membership tests or freeing.

The memory tradeoff is tuned for sparse PID sets. Very dense PID sets can allocate many 2 KiB lower chunks, while very sparse high PIDs can still allocate upper chunks for distant ranges.

Changing bit widths or cache constants affects ABI-like assumptions inside `pid_split()`, `pid_join()`, allocation sizing, and iteration bounds in `pid_list.c`.

## Test/Build Signals

Compile-time validation comes from users such as `pid_list.c`, including the `BUILD_BUG_ON(MAX_PID < PID_MAX_LIMIT)` there. A successful build across 32-bit and 64-bit architectures validates pointer-array sizing and `LOWER_SIZE` arithmetic.

Runtime tests should confirm that splitting and joining cover PIDs near zero, upper2 boundaries, upper1 boundaries, and the maximum allowed PID; that empty upper/lower chunks are detected; and that cache counters remain consistent across allocation, set, clear, and free cycles.

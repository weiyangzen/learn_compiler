# Research: sources/linux/fs/squashfs/decompressor_multi_percpu.c

## Purpose
Implements the per-CPU decompressor model, allocating one algorithm stream per possible CPU and using local locks to serialize use of the current CPU's stream.

## Important APIs/Data Structures
- Per-CPU `struct squashfs_stream` stores an algorithm stream and `local_lock_t`.
- `squashfs_decompressor_percpu` exports create, destroy, decompress, and max-decompressor callbacks.
- `.max_decompressors()` returns `num_possible_cpus()`.

## Control Flow
Create allocates a per-CPU area and initializes one decompressor stream for every possible CPU. Decompression locks the current CPU's stream, invokes the algorithm callback, then unlocks. Destroy iterates all possible CPUs, frees each stream, and releases the per-CPU allocation.

## Dependencies
Depends on percpu allocation, local locks, and algorithm callbacks. It consumes compressor options once during create and frees them after all per-CPU streams are initialized.

## Integration Points
Selected by Kconfig or the `threads=percpu` mount option when `CONFIG_SQUASHFS_CHOICE_DECOMP_BY_MOUNT` is enabled. Used indirectly by `block.c` through `msblk->thread_ops`.

## Risks
Allocation cost scales with possible CPUs, not mounted workload. Failure partway through create must free streams already initialized. CPU-hotplug semantics rely on possible CPU allocation and local locking rather than dynamically creating streams.

## Test/Build Signals
Build requires the local-lock/percpu APIs. Runtime validation should exercise concurrent reads across CPUs and unmount cleanup after both successful and failed mounts.

# Research: sources/linux/samples/bpf/tracex4.bpf.c

## Purpose
- Kernel memory allocation tracing sample that tracks allocation timestamps and removes entries when objects are freed.

## Important APIs/Data Structures
- `struct pair` stores allocation address and timestamp metadata.
- `my_map` is a hash map keyed by allocated object pointer.
- `bpf_prog1()` on `kmem_cache_free` deletes freed object entries.
- `bpf_prog2()` on `kmem_cache_alloc_node_noprof` records returned object pointers with timestamps.

## Control Flow
- Allocation return probes insert object pointer records when a non-null pointer is returned.
- Free probes delete the corresponding pointer from the map.
- The map therefore approximates currently outstanding allocations observed by the probes.

## Dependencies
- Depends on kprobe/kretprobe support and target slab allocator symbol names.
- Uses BPF hash maps and `bpf_ktime_get_ns()`.

## Integration Points
- Loaded by `tracex4_user.c`, which scans the map and prints old objects.
- Provides a sample pattern for leak-style tracing with insert/delete probes.

## Risks
- Allocator symbol names vary by kernel version and configuration.
- Pointer reuse and missed probes can produce misleading outstanding-object results.

## Test/Build Signals
- Runtime signal is map entries for allocations older than the user program's threshold.
- Build signal is verifier acceptance of kprobe and kretprobe sections.

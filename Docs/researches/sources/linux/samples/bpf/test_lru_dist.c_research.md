# Research: sources/linux/samples/bpf/test_lru_dist.c

## Purpose
- User-space stress and comparison tool for BPF LRU hash maps using a provided key distribution, a simulated perfect LRU, and parallel worker processes.

## Important APIs/Data Structures
- `struct pfect_lru_node` and `struct pfect_lru` implement an in-process reference LRU backed by a BPF hash map from key to node pointer.
- `pfect_lru_lookup_or_insert()` tracks reference misses, uniqueness, and recency list movement.
- `create_map()` creates `BPF_MAP_TYPE_LRU_HASH` maps with optional `BPF_F_NO_COMMON_LRU`.
- `run_parallel()` forks workers and pins them to online CPUs using `sched_setaffinity()`.
- `test_lru_loss0()`, `test_lru_loss1()`, `test_parallel_lru_loss()`, and `test_parallel_lru_dist()` exercise different LRU retention patterns.

## Control Flow
- `main()` parses `<dist-file> <lru-size> <nr-tasks>`, reads all keys, caps tasks to possible CPUs, and runs tests for global and per-CPU LRU modes.
- Distribution tests offset each task's keys so workers avoid accidental key sharing, then compare BPF misses against perfect LRU misses.
- Loss tests insert stable and transient keys to observe whether old, active, or new entries are evicted.
- Child processes close inherited map fds when finished; the parent waits and asserts clean status.

## Dependencies
- Depends on libbpf low-level map APIs, `bpf_num_possible_cpus()`, process forking, CPU affinity, and a readable distribution file.
- Uses assertions heavily, so failures abort the process rather than returning structured diagnostics.

## Integration Points
- Integrates with kernel BPF map implementations without loading a BPF program.
- Useful as a sample benchmark/regression tool for LRU hash map eviction behavior across global and per-CPU LRU modes.

## Risks
- The perfect LRU stores user pointers inside a BPF hash map value, which is valid for this process-only comparison but not a kernel/user ABI pattern.
- Randomized and parallel scheduling behavior makes exact eviction counts workload- and CPU-dependent.
- Large distribution files or task counts can consume substantial memory and map capacity.

## Test/Build Signals
- A passing run prints per-test loss and miss summaries for both map flag modes and exits 0.
- Assertions, map creation errors, or worker non-zero status indicate test failure.
- Build signal is successful compilation and link against libbpf without a BPF object.

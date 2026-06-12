# Research: sources/linux/samples/bpf/map_perf_test_user.c

## Purpose
Loads the map performance BPF object, configures map sizes, attaches probes, triggers syscalls across worker processes, and reports map operation throughput.

## Important APIs/Data Structures
Defines `enum test_type`, `test_map_names`, `enum map_idx`, `map_fd`, `test_flags`, `num_map_entries`, `inner_lru_hash_size`, `max_cnt`, pre-test and test function tables, and helpers for LRU, hash, LPM, lookup, process spawning, map fixup, and trie filling.

## Control Flow
`main` parses optional test mask, CPU/task count, map entries, and iteration count. It opens `<argv0>.bpf.o`, optionally resizes maps, loads and attaches programs, fills an LPM trie, then forks one process per task; each process pins itself to a CPU and runs enabled tests by triggering the relevant syscall loops.

## Dependencies
Depends on libbpf, BPF syscall tracing support, sched affinity, fork/wait, raw syscalls, IPv6 connect behavior returning `EBADF`, and paired `map_perf_test.bpf.o`.

## Integration Points
Controls and measures the BPF maps declared in `map_perf_test.bpf.c`. Built as `map_perf_test`.

## Risks
`fill_lpm_trie` uses `hash_map_alloc_idx` for LPM trie updates, which appears suspicious because that index name maps to `hash_map_alloc`. Fixed `links[8]` must match program count. Forking up to online CPU count can be heavy.

## Test/Build Signals
Successful runs print per-CPU lines such as hash/LRU/LPM events per second or lookups per second. Attach/load/map lookup failures are printed.

# Research: sources/linux/tools/testing/selftests/bpf/test_lru_map.c

## Purpose
This standalone user-space test validates LRU hash and LRU per-CPU hash map eviction behavior, ref-bit handling, delete behavior, per-CPU local LRU behavior, and syscall versus datapath lookup differences.

## Important APIs/Data Structures
The test uses libbpf map APIs, `BPF_MAP_TYPE_LRU_HASH`, `BPF_MAP_TYPE_LRU_PERCPU_HASH`, and optional `BPF_F_NO_COMMON_LRU`. Helpers include `create_map()`, `bpf_map_lookup_elem_with_ref_bit()` (loads a tiny BPF program to perform datapath lookup and set ref bit), `map_subset()`, `map_equal()`, `sched_next_online()`, `__tgt_size()`, and `__map_size()`.

## Control Flow
`main()` gets possible CPU count, enables strict libbpf mode, and runs sanity tests 0 through 8 for both map types and both common/per-CPU LRU flag modes. The individual tests create LRU and expected hash maps, perform controlled insert/lookup/delete sequences, optionally pin execution to CPUs or fork child processes, then compare final map contents.

## Dependencies
It depends on libbpf, BPF syscall wrappers, CPU affinity, fork/wait, possible CPU count, and kernel support for LRU map types. It includes BPF instruction macros from the local kernel filter header.

## Integration Points
This is a direct map-behavior regression test. It exercises both syscall map operations and datapath BPF helper lookup behavior against the same LRU maps.

## Risks
The test relies heavily on `assert()`, so compiling with `NDEBUG` would invalidate checks. CPU affinity and online CPU availability affect coverage. Timing and per-CPU LRU internals can be sensitive to kernel implementation changes, and `BPF_F_NO_COMMON_LRU` paths intentionally skip tests that only apply to common LRU.

## Test/Build Signals
Success prints each sanity test with `Pass` and returns zero. Any invariant violation aborts through `assert()`. Map creation failures or unsupported BPF features fail early.

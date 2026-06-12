# Research: sources/linux/tools/testing/selftests/bpf/map_tests/lpm_trie_map_get_next_key.c

## Purpose

`lpm_trie_map_get_next_key.c` is a concurrency regression test for `bpf_map_get_next_key()` on LPM trie maps. It aims to ensure repeated concurrent key iteration over a populated trie does not crash or panic the kernel.

## Important APIs and Data Structures

`struct test_lpm_key` combines a prefix length with a 32-bit payload. `struct get_next_key_ctx` shares the map fd, start/stop flags, loop count, and starting key across worker threads. Threads execute `get_next_key_fn()`, repeatedly calling `bpf_map_get_next_key()`.

## Control Flow

`test_lpm_trie_map_get_next_key()` creates a no-prealloc LPM trie, inserts one key for each prefix length from 0 through the maximum prefix length, and starts up to eight pthreads. After all threads are created, it flips `ctx.start`, each thread performs up to 65,536 get-next-key calls, and the test joins every thread before printing PASS.

## Dependencies

The file depends on libbpf map wrappers, pthreads, Linux BPF UAPI headers, `test_maps.h`, and kernel support for LPM trie maps with `BPF_F_NO_PREALLOC`.

## Integration Points

The entry point is part of the BPF map selftest set. It specifically guards the LPM trie iteration path under concurrent access and complements correctness-heavy LPM trie tests.

## Risks

The test intentionally treats absence of a kernel panic as success, so it does not validate returned key sequences. The shared start and stop booleans are simple synchronization flags rather than strong memory-order primitives, which is acceptable for stress triggering but not a model for production synchronization.

## Test and Build Signals

Successful build needs pthread and libbpf. Runtime success is completion with `test_lpm_trie_map_get_next_key:PASS`; the important failure signals are thread creation errors, map population failures, process crashes, hangs, or kernel warnings/panics during concurrent iteration.

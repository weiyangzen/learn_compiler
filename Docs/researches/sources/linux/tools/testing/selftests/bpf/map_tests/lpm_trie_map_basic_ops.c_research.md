# Research: sources/linux/tools/testing/selftests/bpf/map_tests/lpm_trie_map_basic_ops.c

## Purpose

`lpm_trie_map_basic_ops.c` is a broad selftest for `BPF_MAP_TYPE_LPM_TRIE`. It validates longest-prefix-match lookup semantics, update/delete flags, iteration ordering, string and integer key handling, IP address behavior, and concurrent map operations against both deterministic cases and randomized reference checks.

## Important APIs and Data Structures

The local reference model uses `struct tlpm_node` plus `tlpm_add()`, `tlpm_match()`, `tlpm_delete()`, and `tlpm_clear()` to model a trivial linear longest-prefix matcher. Kernel map keys are represented with `struct bpf_lpm_trie_key_u8`, `struct lpm_trie_bytes_key`, and `struct lpm_trie_int_key`. Test cases exercise `bpf_map_create()`, `bpf_map_update_elem()`, `bpf_map_lookup_elem()`, `bpf_map_delete_elem()`, and `bpf_map_get_next_key()` with `BPF_F_NO_PREALLOC`, `BPF_ANY`, `BPF_NOEXIST`, and `BPF_EXIST`.

## Control Flow

`test_lpm_trie_map_basic_ops()` seeds randomness, runs the reference-model checks, then runs randomized map comparisons for key sizes 1 through 4. It continues through IPv4/IPv6 lookup coverage, deletion behavior, get-next-key ordering, a multithreaded operation stress test, update flag validation, full-map update behavior, string iteration, and integer iteration. Most helper tests create a fresh LPM trie, populate prefixes, assert expected lookup or iteration results, and close the map.

## Dependencies

The file depends on libbpf's raw map syscall wrappers, Linux BPF UAPI definitions, pthreads, endian/address conversion helpers, `test_maps.h`, and `bpf_util.h`. It relies on kernel LPM trie semantics and on the selftest harness macros such as `CHECK`.

## Integration Points

This is part of the BPF map selftest suite and is invoked by the map-tests runner through `test_lpm_trie_map_basic_ops()`. It integrates user-space reference behavior with kernel map operations, making it a regression detector for trie insertion, deletion, traversal, and update flag handling.

## Risks

Randomized coverage can expose ordering and prefix edge cases but may be harder to reproduce without the same seed. The tests depend on exact negative errno behavior such as `-ENOENT`, `-EINVAL`, `-EEXIST`, and `-ENOSPC`. Concurrent get/update/delete coverage is primarily a crash and race regression signal rather than a precise correctness proof for every interleaving.

## Test and Build Signals

Strong signals are successful compilation with pthread and libbpf support, `test_lpm_trie_map_basic_ops()` completing without `assert` or `CHECK` failures, and stable PASS output for all subcases. Kernel-side regressions usually appear as incorrect lookup values, bad iteration order, unexpected errno values, or panics under the multithreaded stress case.

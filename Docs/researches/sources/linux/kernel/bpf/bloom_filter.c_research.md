# Research: sources/linux/kernel/bpf/bloom_filter.c

## Purpose
`bloom_filter.c` implements the keyless `BPF_MAP_TYPE_BLOOM_FILTER` map. It supports push and peek operations for probabilistic membership tests while rejecting lookup/update/delete operations that do not fit bloom filter semantics.

## Important APIs/Data Structures
- `struct bpf_bloom_filter`: embeds `struct bpf_map`, bitset mask, hash seed, number of hash functions, and flexible bitset storage.
- `hash()` computes a jhash/jhash2 value with a per-map seed plus hash-function index.
- Queue-style map ops: `bloom_map_push_elem()` sets bits and `bloom_map_peek_elem()` tests bits.
- Allocation/validation: `bloom_map_alloc_check()`, `bloom_map_alloc()`, `bloom_map_free()`, `bloom_map_check_btf()`, and `bloom_map_mem_usage()`.
- `bloom_filter_map_ops` exports the map operations and BTF ID.

## Control Flow
Map creation rejects nonzero key size, zero value size, zero entries, unsupported flags, and invalid `map_extra`. The lower four bits of `map_extra` choose the number of hash functions, defaulting to five. Allocation estimates an optimal rounded power-of-two bitset size, allocates the map plus bitset, initializes the map, and optionally randomizes `hash_seed`.

At runtime, push hashes the value with each hash function and sets the corresponding bit. Peek hashes the value the same way and returns success only if all bits are set. Pop, delete, next-key, regular lookup, and update return unsupported or invalid errors.

## Dependencies
- BPF map core and map ops dispatch.
- Bitmap bit operations, Jenkins hash helpers, random seed generation, BTF ID support, and BTF key validation.

## Integration Points
- Built with `CONFIG_BPF_SYSCALL` through `kernel/bpf/Makefile`.
- Exposes queue-like `map_push_elem` and `map_peek_elem` operations to BPF programs/userspace.
- Uses `BPF_F_ZERO_SEED` for deterministic hashing when requested.

## Risks
- False positives are expected by design; callers must not treat success as guaranteed membership.
- Bitset sizing can reach very large allocations for large `max_entries` and many hash functions.
- The map is keyless, so BTF must use a void key.

## Test/Build Signals
- Tests should validate creation flags, default and explicit hash counts, deterministic zero seed, push/peek behavior, unsupported operations, keyless BTF, and memory usage reporting.
- Build signal is inclusion via `CONFIG_BPF_SYSCALL=y`.

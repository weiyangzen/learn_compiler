# Research: sources/linux/tools/testing/selftests/bpf/progs/bloom_filter_bench.c

## Purpose
Provides a map-focused BPF benchmark or correctness program. It stresses map update, lookup, bloom-filter membership, or hash-map interaction from BPF code and reports timing or counters through globals.

## Important APIs/Data Structures
Sections: `license`, `.maps`. Maps/data: `array_map` (BPF_MAP_TYPE_ARRAY, key sizeof(__u32, value implicit); `bloom_map` (BPF_MAP_TYPE_BLOOM_FILTER, key implicit, value implicit); `hashmap` (BPF_MAP_TYPE_HASH, key implicit, value implicit). Functions/callbacks: `log_result`, `bloom_callback`, `bloom_lookup`, `bloom_update`, `bloom_hashmap_lookup`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `rand_vals`, `nr_rand_bytes`, `hit_key`, `drop_key`, `false_hit_key`, `value_size`, `hashmap_use_bloom`, `count_false_hits`, `error`. Kernel/user visible structs or local type references: `bpf_map`, `callback_ctx`. Helper/kfunc calls observed: `bpf_for_each_map_elem`, `bpf_get_prandom_u32`, `bpf_get_smp_processor_id`, `bpf_map_lookup_elem`, `bpf_map_peek_elem`, `bpf_map_push_elem`.

## Control Flow
A benchmark entrypoint runs a bounded loop or map-iteration callback, performs repeated map operations, records timestamps or hit counters, and exposes the result through globals for the user-space benchmark harness.

## Dependencies
Includes: `errno.h`, `linux/bpf.h`, `stdbool.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on test_loader BTF decl-tag annotations.

## Integration Points
Used by benchmark or map selftests that prepopulate maps, run the BPF program repeatedly, and read global timing/counter state. It integrates with libbpf-generated skeleton data sections.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`; benchmark signal is nonzero timing/counter output and stable map operation success.

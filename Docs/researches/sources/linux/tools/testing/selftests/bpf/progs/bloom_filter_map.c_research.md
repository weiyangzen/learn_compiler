# Research: sources/linux/tools/testing/selftests/bpf/progs/bloom_filter_map.c

## Purpose
Provides a map-focused BPF benchmark or correctness program. It stresses map update, lookup, bloom-filter membership, or hash-map interaction from BPF code and reports timing or counters through globals.

## Important APIs/Data Structures
Sections: `license`, `.maps`. Maps/data: `map_random_data` (BPF_MAP_TYPE_ARRAY, key __u32, value __u32); `outer_map` (BPF_MAP_TYPE_ARRAY_OF_MAPS, key int, value int). Functions/callbacks: `check_elem`, `inner_map`, `check_bloom`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `error`. Kernel/user visible structs or local type references: `bpf_map`, `map_bloom_type`, `callback_ctx`. Helper/kfunc calls observed: `bpf_for_each_map_elem`, `bpf_map_lookup_elem`, `bpf_map_peek_elem`.

## Control Flow
A benchmark entrypoint runs a bounded loop or map-iteration callback, performs repeated map operations, records timestamps or hit counters, and exposes the result through globals for the user-space benchmark harness.

## Dependencies
Includes: `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on test_loader BTF decl-tag annotations.

## Integration Points
Used by benchmark or map selftests that prepopulate maps, run the BPF program repeatedly, and read global timing/counter state. It integrates with libbpf-generated skeleton data sections.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`; benchmark signal is nonzero timing/counter output and stable map operation success.

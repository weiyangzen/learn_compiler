# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_hashmap_full_update_bench.c

## Purpose
Provides a map-focused BPF benchmark or correctness program. It stresses map update, lookup, bloom-filter membership, or hash-map interaction from BPF code and reports timing or counters through globals.

## Important APIs/Data Structures
Sections: `license`, `.maps`. Maps/data: `hash_map_bench` (BPF_MAP_TYPE_HASH, key u32, value u64). Functions/callbacks: `loop_update_callback`, `benchmark`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `nr_loops`. Kernel/user visible structs or local type references: none declared in this file. Helper/kfunc calls observed: `bpf_get_smp_processor_id`, `bpf_ktime_get_ns`, `bpf_loop`, `bpf_map_update_elem`.

## Control Flow
A benchmark entrypoint runs a bounded loop or map-iteration callback, performs repeated map operations, records timestamps or hit counters, and exposes the result through globals for the user-space benchmark harness.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`. Defined macros: `MAX_ENTRIES`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test_loader BTF decl-tag annotations.

## Integration Points
Used by benchmark or map selftests that prepopulate maps, run the BPF program repeatedly, and read global timing/counter state. It integrates with libbpf-generated skeleton data sections.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`; benchmark signal is nonzero timing/counter output and stable map operation success.

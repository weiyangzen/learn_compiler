# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_iter_bpf_hash_map.c

## Purpose
Implements BPF iterator selftest logic for sections `license, .maps, .maps, .maps, iter/bpf_map_elem`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: `license`, `.maps`, `iter/bpf_map_elem`, `iter.s/bpf_map_elem`. Maps/data: `hashmap1` (BPF_MAP_TYPE_HASH, key struct key_t, value __u64); `hashmap2` (BPF_MAP_TYPE_HASH, key __u64, value __u64); `hashmap3` (BPF_MAP_TYPE_HASH, key struct key_t, value __u32). Functions/callbacks: `dump_bpf_hash_map`, `sleepable_dummy_dump`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `in_test_mode`, `key_sum_a`, `val_sum`. Kernel/user visible structs or local type references: `key_t`, `bpf_iter__bpf_map_elem`, `seq_file`, `bpf_map`. Helper/kfunc calls observed: `bpf_map_delete_elem`, `bpf_map_update_elem`.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`, `iter/bpf_map_elem`, `iter.s/bpf_map_elem`; iterator run should produce expected seq output or global counter changes without verifier rejection.

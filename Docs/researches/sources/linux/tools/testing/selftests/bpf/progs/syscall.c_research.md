# Research: sources/linux/tools/testing/selftests/bpf/progs/syscall.c

## Purpose

This BPF syscall program selftest creates BTF, loads a BPF program, creates maps, and updates an outer map from inside BPF using `bpf_sys_bpf`/`bpf_sys_close` helper calls.

## Important APIs/Data Structures

- Functions/program labels: `ptr_to_u64`, `btf_load`, `load_prog`, `update_outer_map`.
- BPF helpers/kfunc calls: `bpf_sys_bpf`, `bpf_map_lookup_elem`, `bpf_sys_close`.
- Map definitions: `bpf_attr_array (BPF_MAP_TYPE_ARRAY)`, `outer_array_map (BPF_MAP_TYPE_ARRAY_OF_MAPS)`.
- Important structs/types referenced or declared include `bpf_map`, `args`, `inner_map_type`, `btf_blob`, `btf_header`, `bpf_insn`.
- Compile-time configuration/macros visible in the file include `BTF_INFO_ENC`, `BTF_TYPE_ENC`, `BTF_INT_ENC`, `BTF_TYPE_INT_ENC`.
- Global state used as selftest signals includes `btf_load_attr`, `license`, `insns`, `map_create_attr`, `map_update_attr`, `key`, `value`, `prog_load_attr`, `attr_sz`.

## Control Flow

- The BPF syscall program builds attribute structures in BPF memory, calls `bpf_sys_bpf` to create BTF/maps/programs, stores returned FDs or errors, updates an outer map, and closes descriptors with `bpf_sys_close`.

## Dependencies

- Direct includes: `linux/stddef.h`, `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `../../../tools/include/linux/filter.h`, `linux/btf.h`, `string.h`, `errno.h`, `bpf_misc.h`.
- Runtime helper/kfunc dependencies: `bpf_sys_bpf`, `bpf_map_lookup_elem`, `bpf_sys_close`.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`, `syscall`.
- User-space tests can configure or inspect map state through `bpf_attr_array (BPF_MAP_TYPE_ARRAY)`, `outer_array_map (BPF_MAP_TYPE_ARRAY_OF_MAPS)`.

## Risks

- The main risk is changing small verifier-focused patterns whose exact acceptance or rejection is the purpose of the selftest.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.

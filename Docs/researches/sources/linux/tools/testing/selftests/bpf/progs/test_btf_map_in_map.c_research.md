# Research: sources/linux/tools/testing/selftests/bpf/progs/test_btf_map_in_map.c

## Purpose

This BTF selftest validates BTF map metadata or BTF.ext line/function information by loading maps and programs with intentionally specific key/value, map-in-map, or declaration-tag layouts.

## Important APIs/Data Structures

- Functions/program labels: `handle__sys_enter`.
- BPF helpers/kfunc calls: `bpf_map_lookup_elem`, `bpf_map_update_elem`.
- Map definitions: `outer_arr (BPF_MAP_TYPE_ARRAY)`, `outer_arr_dyn (BPF_MAP_TYPE_ARRAY)`.
- Important structs/types referenced or declared include `inner_map`, `inner_map_sz2`, `outer_arr`, `as`, `inner_map_sz3`, `inner_map_sz4`, `outer_arr_dyn`, `outer_hash`, `sockarr_sz1`, `sockarr_sz2`, `outer_sockarr_sz1`.

## Control Flow

- The tracepoint/dummy program performs simple map lookups or updates so the loader has to preserve and validate the file's BTF-declared key/value, map-in-map, or declaration-tag metadata.

## Dependencies

- Direct includes: `linux/bpf.h`, `bpf/bpf_helpers.h`.
- Runtime helper/kfunc dependencies: `bpf_map_lookup_elem`, `bpf_map_update_elem`.
- Depends on BTF/CO-RE relocation metadata emitted by clang and consumed by libbpf during selftest loading.

## Integration Points

- Libbpf discovers this file through its section names: `.maps`, `raw_tp/sys_enter`, `license`.
- User-space tests can configure or inspect map state through `outer_arr (BPF_MAP_TYPE_ARRAY)`, `outer_arr_dyn (BPF_MAP_TYPE_ARRAY)`.

## Risks

- Results depend on BTF layout and CO-RE relocation semantics; local structure-name flavors and field existence checks must match harness expectations.
- Optimizing away output globals or changing section names can make user-space comparisons fail even if the C code compiles.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: output globals or map values are compared against expected BTF/CO-RE relocation results.

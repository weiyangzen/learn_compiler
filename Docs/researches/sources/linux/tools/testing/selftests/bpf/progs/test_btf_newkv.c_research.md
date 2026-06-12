# Research: sources/linux/tools/testing/selftests/bpf/progs/test_btf_newkv.c

## Purpose

This BTF selftest validates BTF map metadata or BTF.ext line/function information by loading maps and programs with intentionally specific key/value, map-in-map, or declaration-tag layouts.

## Important APIs/Data Structures

- Functions/program labels: `test_long_fname_2`, `test_long_fname_1`, `_dummy_tracepoint`.
- BPF helpers/kfunc calls: `bpf_map_lookup_elem`.
- Map definitions: `btf_map (BPF_MAP_TYPE_ARRAY)`.
- Important structs/types referenced or declared include `ipv_counts`.

## Control Flow

- The tracepoint/dummy program performs simple map lookups or updates so the loader has to preserve and validate the file's BTF-declared key/value, map-in-map, or declaration-tag metadata.

## Dependencies

- Direct includes: `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf_legacy.h`.
- Runtime helper/kfunc dependencies: `bpf_map_lookup_elem`.
- Depends on BTF/CO-RE relocation metadata emitted by clang and consumed by libbpf during selftest loading.

## Integration Points

- Libbpf discovers this file through its section names: `.maps`, `dummy_tracepoint`, `license`.
- User-space tests can configure or inspect map state through `btf_map (BPF_MAP_TYPE_ARRAY)`.

## Risks

- Results depend on BTF layout and CO-RE relocation semantics; local structure-name flavors and field existence checks must match harness expectations.
- Optimizing away output globals or changing section names can make user-space comparisons fail even if the C code compiles.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: output globals or map values are compared against expected BTF/CO-RE relocation results.

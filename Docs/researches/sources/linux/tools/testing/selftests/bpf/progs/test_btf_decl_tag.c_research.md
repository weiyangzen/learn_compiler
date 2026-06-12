# Research: sources/linux/tools/testing/selftests/bpf/progs/test_btf_decl_tag.c

## Purpose

This BTF selftest validates BTF map metadata or BTF.ext line/function information by loading maps and programs with intentionally specific key/value, map-in-map, or declaration-tag layouts.

## Important APIs/Data Structures

- Functions/program labels: `foo`, `BPF_PROG`.
- BPF helpers/kfunc calls: `bpf_map_update_elem`.
- Map definitions: `hashmap1 (BPF_MAP_TYPE_HASH)`.
- Important structs/types referenced or declared include `key_t`.
- Global state used as selftest signals includes `__tag2`, `skip_tests`.

## Control Flow

- The tracepoint/dummy program performs simple map lookups or updates so the loader has to preserve and validate the file's BTF-declared key/value, map-in-map, or declaration-tag metadata.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`.
- Runtime helper/kfunc dependencies: `bpf_map_update_elem`.
- Depends on BTF/CO-RE relocation metadata emitted by clang and consumed by libbpf during selftest loading.

## Integration Points

- Libbpf discovers this file through its section names: `.maps`, `fentry/bpf_fentry_test1`.
- User-space tests can configure or inspect map state through `hashmap1 (BPF_MAP_TYPE_HASH)`.

## Risks

- Results depend on BTF layout and CO-RE relocation semantics; local structure-name flavors and field existence checks must match harness expectations.
- Optimizing away output globals or changing section names can make user-space comparisons fail even if the C code compiles.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: output globals or map values are compared against expected BTF/CO-RE relocation results.

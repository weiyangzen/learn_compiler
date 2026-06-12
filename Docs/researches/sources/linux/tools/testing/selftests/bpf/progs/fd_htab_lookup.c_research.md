# Research: sources/linux/tools/testing/selftests/bpf/progs/fd_htab_lookup.c

## Purpose
Map selftest focused on hash/array map lookup, update, reuse, or map-in-map behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map outer_map (BPF_MAP_TYPE_HASH_OF_MAPS)`
Type declarations visible in this file include `struct inner_map_type`.

## Control Flow
- No loadable `SEC(...)` program is defined; this file contributes declarations, constants, or inline helpers consumed by other selftests.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.

## Integration Points
- Included by neighboring BPF programs at compile time; it has no standalone attach point in this source.
- Maps provide the user-space synchronization surface: `outer_map (BPF_MAP_TYPE_HASH_OF_MAPS)`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.

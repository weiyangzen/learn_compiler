# Research: sources/linux/tools/lib/bpf/relo_core.c

## Purpose
Implements BPF CO-RE relocation calculation and instruction patching for libbpf and kernel-side loader use. It parses BTF relocation access strings, matches local BTF types against target candidates, computes replacement values, and patches BPF instructions or poisons unresolved instructions for verifier handling.

## Important APIs/Data Structures
Exports `bpf_core_parse_spec`, `bpf_core_calc_relo_insn`, `bpf_core_patch_insn`, `bpf_core_format_spec`, `bpf_core_types_are_compat`, and `bpf_core_types_match`. Core state is carried in `struct bpf_core_spec`, `struct bpf_core_accessor`, `struct bpf_core_relo_res`, and candidate lists from `relo_core.h`. Relocation kinds are grouped as field, type, or enum-value based.

## Control Flow
`bpf_core_parse_spec` converts `access_str_off` strings into raw and high-level accessors. `bpf_core_spec_match` walks target BTF, resolving named fields through anonymous members and arrays. `bpf_core_calc_relo` computes original and target relocation values, including bitfield shifts and memory-size adjustment rules. `bpf_core_calc_relo_insn` iterates candidates, prunes compatible matches, rejects ambiguity, and returns a relocation result. `bpf_core_patch_insn` validates expected instruction values, patches immediates, offsets, LDIMM64 pairs, or memory sizes, and poisons unsupported unresolved accesses.

## Dependencies
Depends on BTF helpers, `linux/bpf.h`, `btf.h`, `libbpf_internal.h`, byte order macros, verifier logging in kernel builds, and libbpf error/log helpers in user builds.

## Integration Points
Used by libbpf object loading and by generated or in-kernel loader paths to relocate CO-RE programs against target BTF. It consumes `struct bpf_core_relo` metadata and produces values applied to `struct bpf_insn`.

## Risks
Incorrect BTF compatibility rules can accept unsafe field accesses or reject valid kernels. Ambiguous candidates, anonymous root types, bitfields, enum64 handling, and memory-size adjustments are sensitive. Poisoning assumes verifier dead-code elimination will remove unreachable instructions.

## Test/Build Signals
Build must cover both `__KERNEL__` and user-space paths. Useful tests need CO-RE field offset/size/existence, type existence/match/size, enum value, bitfield, flexible-array, multiple-candidate ambiguity, and instruction-class patching cases.

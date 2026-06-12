# Research: sources/linux/tools/testing/selftests/bpf/bpf_arena_common.h

## Purpose
Centralizes address-space annotations, casts, page constants, and arena kfunc declarations for BPF arena selftest code.

## Important APIs/data structures
Defines `__arena`, `__arena_global`, `__arg_arena`, `cast_kern`, `cast_user`, `arena_container_of`, `arena_base(map)`, and declarations/stubs for `bpf_arena_alloc_pages`, `bpf_arena_reserve_pages`, and `bpf_arena_free_pages`.

## Control flow
Preprocessor branches separate BPF compilation from user-space compilation and further account for compiler support for address-space casts. BPF builds declare weak kfuncs; user-space builds provide no-op stubs and a weak `arena` symbol.

## Dependencies
Relies on BPF compiler defines such as `__BPF__`, `__BPF_FEATURE_ADDR_SPACE_CAST`, `SEC`, and kernel page-size definitions.

## Integration points
Included by all arena helper headers and lets the same header-only code be parsed in BPF and user-space contexts.

## Risks
Address-space behavior is compiler- and kernel-feature-sensitive. Incorrect casts can lead to verifier rejection or invalid pointer interpretation.

## Test/build signals
Successful compilation in both BPF and user-space tests is the key signal; arena allocation only works in BPF programs with a compatible arena map.

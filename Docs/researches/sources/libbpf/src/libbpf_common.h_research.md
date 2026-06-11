# Research: sources/libbpf/src/libbpf_common.h

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/libbpf_common.h`
- Purpose: shared public macros for symbol visibility, deprecation tagging, API version gating, overload shims, and safe initialization/reset of extensible option structs.
- Important symbols/configuration: `LIBBPF_API` defaults to `visibility("default")`; `LIBBPF_DEPRECATED_SINCE()` conditionally marks APIs deprecated based on `LIBBPF_MAJOR_VERSION`/`LIBBPF_MINOR_VERSION`; `___libbpf_overload` macros emulate argument-count overloading for compatibility; `LIBBPF_OPTS` and `LIBBPF_OPTS_RESET` zero-fill structs and set `.sz`.
- Dependencies/integration: includes `libbpf_version.h` and uses libc `memset`/`memcpy`. `LIBBPF_OPTS` is used throughout the C sources and in public examples to construct option structs that cooperate with `OPTS_VALID` checks from `libbpf_internal.h`.
- Risks: the compound-literal/padding-zeroing trick is practical but explicitly “not guaranteed”; it depends on compiler behavior enough that public structs still need runtime validation. The overload macros are preprocessor-heavy and easy to misuse if argument counts change.
- Study notes: this header explains the design pattern seen all over libbpf: extensible structs with `.sz` plus zeroed tail bytes for compatibility.

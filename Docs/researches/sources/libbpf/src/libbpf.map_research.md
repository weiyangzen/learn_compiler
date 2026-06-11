# Research: sources/libbpf/src/libbpf.map

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/libbpf.map`
- Purpose: GNU ld version script controlling which symbols are exported from shared libbpf and which symbol version each export belongs to.
- Important symbols/configuration: versions progress from `LIBBPF_0.0.1` through `LIBBPF_1.8.0`; each block adds new `global:` exports and inherits the previous version. `local: *;` in the first block hides everything else.
- ABI role: this is the shared-library ABI contract. It lets old binaries keep resolving older symbol versions while newer APIs are added without breaking compatibility. It also documents when public APIs first appeared.
- Dependencies/integration: must stay aligned with declarations in `libbpf.h`/`libbpf_legacy.h` and with implementation-side symbol-versioning helpers in `libbpf_internal.h` (`DEFAULT_VERSION`, `COMPAT_VERSION`).
- Risks: any mismatch between this map and actual exported implementation names will cause link/load failures. Removing or moving symbols across versions is ABI-breaking. Compatibility aliases like `bpf_program__get_type` vs `bpf_program__type` show that legacy names remain exported intentionally.
- Study notes: this file is the fastest way to identify public ABI growth over time and to separate genuinely public API from internal helpers.

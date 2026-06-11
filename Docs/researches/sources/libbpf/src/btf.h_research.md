# Research: sources/libbpf/src/btf.h

Source group: `group-004755-654a8dadace4`
Grouped report: `Docs/researches/groups/group-004755-654a8dadace4_research.md`

## `sources/libbpf/src/btf.h`

- **Purpose:** Public libbpf BTF API surface plus inline helpers for inspecting raw `struct btf_type` records. It defines the stable entry points for creating, parsing, querying, mutating, deduplicating, relocating, permuting, and dumping BTF/BTF.ext data.
- **Important symbols/configuration:** Section-name constants (`BTF_ELF_SEC`, `BTF_EXT_ELF_SEC`, `BTF_BASE_ELF_SEC`, `MAPS_ELF_SEC`), opaque handles (`struct btf`, `struct btf_ext`, `struct btf_dump`), and option structs (`btf_new_opts`, `btf_dedup_opts`, `btf_permute_opts`, dump options) shape caller behavior. The API set is broad: constructors/parsers (`btf__new*`, `btf__parse*`), kernel load/fetch, lookup/resolution (`btf__find_by_name*`, `btf__resolve_*`, `btf__align_of`), mutation (`btf__add_*`), transforms (`btf__dedup`, `btf__relocate`, `btf__permute`, `btf__distill_base`), and dumping. Inline helpers such as `btf_kind`, `btf_vlen`, `btf_is_*`, `btf_array`, `btf_members`, `btf_params`, `btf_var_secinfos`, and enum/member bitfield accessors are key for ABI-aware consumers.
- **Dependencies:** Relies on kernel UAPI `linux/btf.h` and `linux/types.h`, plus libbpf export macros from `libbpf_common.h`. It adds compatibility `#define`s for newer `BTF_KIND_*` values when system headers lag behind.
- **Integration role:** This header is the contract consumed by libbpf users and other libbpf source files. Its inline accessors mirror the packed on-wire BTF layout, so callers can traverse type records without depending on private implementation structures from `btf.c`.
- **Risks:** The inline casts assume the trailing payload after `struct btf_type` exactly matches kernel BTF layout; misuse on invalid/unvalidated data is unsafe. Compatibility macros help older kernel headers, but callers still need runtime support in the implementation. `btf_enum64_value()` intentionally bypasses a concrete struct definition and assumes a fixed three-`u32` layout, which is pragmatic but ABI-sensitive.
- **Study notes:** Treat this as the API map for `btf.c`. The doc comments encode important sequencing rules: e.g. `btf__add_struct()` followed by `btf__add_field()`, `btf__add_func_proto()` followed by params, split-vs-base expectations for `btf__new_split()` and `btf__permute()`. The inline predicates and accessors are the quickest way to understand how libbpf expects callers to inspect raw BTF records.

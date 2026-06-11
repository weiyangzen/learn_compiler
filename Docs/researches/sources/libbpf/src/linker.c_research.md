# Research: sources/libbpf/src/linker.c

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/linker.c`
- Purpose: implementation of libbpf’s static BPF linker, which merges multiple relocatable BPF ELF objects into a single relocatable ELF while reconciling ELF sections, symbols, relocations, BTF, and `.BTF.ext`.
- Important symbols/configuration: core state structs are `src_sec`, `src_obj`, `glob_sym`, `dst_sec`, and `bpf_linker`; public entry points are `bpf_linker__new`, `bpf_linker__new_fd`, `bpf_linker__add_file`, `bpf_linker__add_fd`, `bpf_linker__add_buf`, `bpf_linker__finalize`, and `bpf_linker__free`.
- ELF/BTF flow: `linker_load_obj_file()` parses and sanity-checks input ELF/BTF/BTF.ext; section data is merged by name via `linker_append_sec_data()`; global/local symbol tables are rebuilt and deduplicated by `linker_append_elf_sym()`; relocations are remapped in `linker_append_elf_relos()`; BTF types are appended/remapped in `linker_append_btf()`; final `.BTF` and `.BTF.ext` are synthesized in `finalize_btf()`/`finalize_btf_ext()`.
- Matching logic: global symbol merging is strict. Strong/weak ELF semantics are enforced, externs require BTF, BTF compatibility is checked recursively by `glob_sym_btf_matches()`, and `.maps` definitions get special structural comparison through `parse_btf_map_def()` and `map_defs_match()`.
- Dependencies/integration: depends heavily on `libelf`, `btf.h`, `libbpf_internal.h`, and `strset.h`. It reuses many internal helpers: option validation, realloc wrappers, endianness helpers, BTF field iteration, map-def parsing, and memfd helpers.
- Risks: this is one of the most correctness-sensitive files in the subset. It manually rebuilds ELF layout, does byte-order conversions for executable sections, rewrites relocation targets, and mutates BTF type graphs. Error handling often assumes strict invariants about section names, symbol forms, and BTF completeness; unusual compiler output can fail hard. Extern resolution depends on consistent BTF metadata across objects.
- Study notes: read it as a pipeline: load/sanity check -> merge raw sections -> merge symbols/relos -> merge BTF/BTF.ext -> dedup/finalize output. The interplay between ELF symbol resolution and BTF type reconciliation is the key concept.

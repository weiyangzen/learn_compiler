# Research: sources/libabigail/src/abg-writer.cc

Source group: `group-004741-4d3f98959d8e`
Grouped report: `Docs/researches/groups/group-004741-4d3f98959d8e_research.md`

## `sources/libabigail/src/abg-writer.cc`
Purpose: this is libabigail’s ABIXML serializer. It turns IR objects such as `corpus`, `corpus_group`, `translation_unit`, declarations, types, templates, and ELF symbols into the native XML format used by `abidw`/related tooling, and also exposes debugging `dump(...)` helpers at file end.

Important symbols and flow:
- `xml_writer::write_context` is the central state carrier. It owns output options (`annotate`, `show_locs`, `write_architecture`, `write_corpus_path`, `write_comp_dir`, `write_elf_needed`, `write_undefined_symbols`, `write_parameter_names`, `short_locs`, `write_default_sizes`, `type_id_style`) plus emitted/referenced tracking sets and type/template ID maps.
- `id_manager` generates stable per-run IDs; `write_context::get_id_for_type` supports `SEQUENCE_TYPE_ID_STYLE` and `HASH_TYPE_ID_STYLE`, using pretty-print strings plus FNV hashing for the latter.
- Serialization dispatch is split by IR kind: `write_type`, `write_decl`, `write_translation_unit`, `write_corpus`, `write_corpus_group`, with many leaf writers such as `write_pointer_type_def`, `write_function_decl`, `write_class_decl`, `write_elf_symbol`.
- The emitted/referenced bookkeeping is important for ABI completeness: writers call `record_type_as_referenced`, then later `write_referenced_types` backfills types that were only pointed/referred to.
- XML metadata helpers include `write_location`, `write_visibility`, `write_binding`, `write_type_hash_and_cti`, `write_naming_typedef`, symbol attribute writers, and comment-based `annotate(...)` overloads.

Dependencies and integration role:
- Depends heavily on libabigail IR APIs from `abg-ir-priv.h`, `abg-corpus.h`, `abg-fwd.h`, `abg-config.h`, hashing support, symbol abstractions, and XML escaping helpers from `abg-libxml-utils.h`.
- It sits at the ABI export boundary: downstream tools/tests rely on its ordering, ID assignment, and omission rules for stable XML output. The explicit sorting of referenced types and canonical types exists to keep repeated serializations deterministic.

Risks and notable code issues visible here:
- `write_context::has_non_emitted_referenced_types()` appears semantically inverted: it returns `false` when it finds a non-emitted referenced type, despite the name suggesting the opposite. Callers in `write_translation_unit` read as if they expect true when such types exist.
- `write_class_decl` decl-only-class aggregation looks wrong:
  - `if (member_types.find(m) != member_types.end()) member_types.insert(m);`
  - This inserts only already-present elements, so first-time member types are skipped.
- Same decl-only-class path closes with `o << indent << "</class-decl>\n";`, which writes the numeric indent value into XML instead of spaces.
- `write_template_tparameter` loops over `p` but calls `write_template_parameter(decl, ...)` instead of `*p`; that is a strong sign of accidental self-recursion / wrong serialization.
- `write_union_decl` uses `look_through_decl_only_class(d)` rather than a union-specific helper; this is suspicious for correctness.
- A few XML attributes are emitted without escaping, e.g. dependency names in `write_elf_needed`, enumerator names, and some namespace/version fields. If those values can contain XML-sensitive characters, output may be malformed.

Study notes:
- Read this file as a serializer state machine: first understand `write_context`, then the dispatchers (`write_type`, `write_decl`, `write_translation_unit`, `write_corpus`), then the individual leaf writers.
- The most ABI-sensitive behaviors are type ID generation, canonical-vs-noncanonical handling, referenced-type backfilling, and symbol/reference emission filtering.
- The file mixes policy and formatting; if debugging output instability, inspect sorting paths and the `m_type_id_style` branch first.

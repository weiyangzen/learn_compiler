# Research: sources/libabigail/include/abg-reader.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-reader.h`
- Purpose: declares ABIXML frontend entry points for reading translation units, corpora, and corpus groups from files, buffers, and streams.
- Important symbols:
  - `read_translation_unit_from_file/buffer/istream`
  - `read_translation_unit(fe_iface&)`
  - `create_reader(...)` overloads
  - `read_corpus_from_abixml`, `read_corpus_from_abixml_file`
  - `read_corpus_group_from_input/abixml/abixml_file`
  - `consider_types_not_reachable_from_public_interfaces`
  - optional debug helper `load_canonical_type_ids`
- Dependencies: `abg-corpus.h`, `abg-suppression.h`, `abg-fe-iface.h`, streams.
- Integration role: XML-based frontend parallel to ELF/DWARF readers; converts libabigail’s native XML serialization back into IR/corpus objects.
- Risks:
  - Function naming is broad and overload-heavy; caller must choose between translation unit, corpus, and corpus-group entry points carefully.
  - Behavior toggles such as reachability handling are side-effectful on `fe_iface`.
- Study notes: this is the ABIXML-facing mirror of the ELF reader stack; compare with `abg-dwarf-reader.h` for frontend symmetry.

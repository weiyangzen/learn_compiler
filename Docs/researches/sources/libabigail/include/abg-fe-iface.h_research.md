# Research: sources/libabigail/include/abg-fe-iface.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-fe-iface.h`
- Purpose: base interface for all libabigail frontends that deserialize some source format into IR/corpus objects.
- Important symbols:
  - `fe_iface::status`: bitmask-like read status values.
  - `options_type`: shared frontend options (`load_all_types`, `load_undefined_interfaces`, logging, kernel mode, ODR assumptions).
  - Corpus/group management: `corpus()`, `corpus_group()`, `main_corpus_from_current_group()`, `should_reuse_type_from_corpus_group()`.
  - Export bookkeeping: `add_fn_to_exported_or_undefined_decls`, `add_var_to_exported_or_undefined_decls`.
  - Pure virtual `read_corpus(status&)`.
- Dependencies: `abg-ir.h`, `abg-suppression.h`.
- Integration role: central abstraction that unifies ABIXML, ELF, DWARF, and other readers under shared options/state.
- Risks:
  - `status` is an enum used as bitflags; correctness depends on helper operators declared below.
  - Holds mutable frontend state and corpus-group reuse policy in one object, so reinitialization order matters.
- Study notes: treat `options_type` as the runtime policy object for all readers; many later APIs thread `environment&` plus frontend options through this base.

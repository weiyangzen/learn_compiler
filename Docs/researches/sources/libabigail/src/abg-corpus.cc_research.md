# Research: sources/libabigail/src/abg-corpus.cc

Source group: `group-004735-29d497b752a2`
Grouped report: `Docs/researches/groups/group-004735-29d497b752a2_research.md`

## `sources/libabigail/src/abg-corpus.cc`
Purpose: implements corpus and corpus-group behavior: exported decl collection, symbol-table views, reachability bookkeeping, and group aggregation.

- `corpus::exported_decls_builder` is the public wrapper around the private builder in `abg-corpus-priv.h`. Its key entry points are:
  - `maybe_add_fn_to_exported_fns`
  - `maybe_add_var_to_exported_vars`
  - `fn_id_maps_to_several_fns`
- `corpus::priv` lazy-builds multiple symbol-derived caches from `symtab_`:
  - sorted defined/undefined function and variable symbols,
  - name-to-symbol multimaps,
  - unreferenced symbols not attached to exported decls.
- Corpus object responsibilities visible here:
  - translation unit membership and lookup by absolute path,
  - format version init from `environment::get_config()`,
  - path/needed/soname/architecture metadata,
  - exported vs undefined function/variable collections,
  - reachable vs non-reachable public-interface types,
  - regex and symbol-ID keep/suppress controls,
  - sorting and lookup of exported decls.
- `maybe_drop_some_exported_decls()` reapplies the same keep/suppress policy after initial build, acting as a cleanup pass on already collected exports.
- `corpus_group` aggregates multiple corpora, deduping functions/variables by interned ID and merging symbol maps / unreferenced symbols / public type reachability state.
- Dependencies: `abg-reader.h`, `abg-writer.h`, `abg-symtab-reader.h`, tools utils, IR private helpers, regex-based filtering via the builder, and ELF symbol abstractions.
- Integration role: this is the hub object that readers populate and diff/report code later consumes. Most higher-level ABI operations flow through this implementation.
- Risks:
  - `corpus_group::get_sorted_fun_symbols()` and `get_sorted_var_symbols()` use `j != ...begin()` instead of `j != ...end()`, so their inner loops never execute; sorted group symbol lists stay empty.
  - Lazy caches are not invalidated when `symtab_`, exported decls, or keep/suppress lists change after first access.
  - `lookup_variables()` assumes `get_exported_decls_builder()` is usable; it dereferences builder-private maps directly.
  - `operator==` compares translation units in sequence only; other corpus metadata and symbols are ignored here.
- Study notes: trace `readers -> exported_decls_builder -> corpus::{sort,lookup,get_unreferenced_*}` to understand how raw symbol/debug info becomes the ABI surface.

# Research: sources/libabigail/include/abg-corpus.h

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/include/abg-corpus.h`
- Purpose: public API for the ABI corpus model: translation-unit aggregation, exported symbol/decl management, and multi-corpus grouping.
- Important symbols: `ir::corpus`, `corpus::origin` bitmask, `exported_decls_builder`, and `corpus_group`; APIs for symbol maps, function/variable lookup, reachability recording, suppress/keep regex lists, and corpus metadata such as soname and architecture.
- Dependencies: `abg-ir.h` and the IR ecosystem it defines (`translation_unit`, `function_decl`, `var_decl`, symbol types, environment, interned strings).
- Integration role: readers populate corpora from DWARF/CTF/BTF/XML; the comparison subsystem consumes corpora/corpus groups to compute ABI differences.
- Risks: large ownership-rich interface with many lazily built maps/vectors; origin bitmask semantics and reachability/export filtering can materially change downstream diff results.
- Study notes: start with `corpus` as the unit of ABI content, then `corpus_group` as a merged view; exported decl filtering is central to what counts as the public ABI.

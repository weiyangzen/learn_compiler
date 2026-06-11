# Research: sources/libabigail/src/abg-fe-iface.cc

Source group: `group-004736-c1ed4c7f6add`
Grouped report: `Docs/researches/groups/group-004736-c1ed4c7f6add_research.md`

## `sources/libabigail/src/abg-fe-iface.cc`
- Purpose: implements `fe_iface`, the common base for ABI-reading front-ends. It manages corpus path, options, suppressions, current corpus/group objects, exported-vs-undefined declaration routing, and status flags.
- Important symbols/configuration:
  - `fe_iface::priv` stores `corpus_path`, `dt_soname`, `options`, suppressions, `corpus`, and `corpus_group`.
  - `options_type` currently just wraps `environment& env`.
  - Corpus helpers: `corpus()`, `corpus_group()`, `main_corpus_from_current_group()`, `current_corpus_is_main_corpus_from_current_group()`, `should_reuse_type_from_corpus_group()`.
  - Suppression helpers: `suppressions()`, `add_suppressions()`.
  - Declaration routing: `add_fn_to_exported_or_undefined_decls`, `add_var_to_exported_or_undefined_decls`.
  - Status utilities: bitwise operators for `fe_iface::status` and `status_to_diagnostic_string`.
- Dependencies: `abg-corpus.h`, `abg-fe-iface.h`, suppression machinery, IR corpus types.
- Integration role: shared state and policy layer for ELF/DWARF/CTF readers; it standardizes how front-ends build and annotate corpora.
- Risks:
  - `fe_iface::priv` constructor initializes `corpus_path(path)` and then immediately calls `initialize()`, which clears `corpus_path`; subclasses must repopulate it later.
  - `status_to_diagnostic_string()` concatenates messages without separators, so multiple flags produce merged text.
  - `should_reuse_type_from_corpus_group()` returns `corpus_group()` from a function declared as `corpus_sptr`; the intended type relationship is not visible here and is worth verifying in the class definitions.
- Study notes: this file explains front-end shared semantics more than parsing logic. It is useful for understanding corpus construction and suppression application points.

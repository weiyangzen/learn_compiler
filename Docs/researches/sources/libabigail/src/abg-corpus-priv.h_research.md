# Research: sources/libabigail/src/abg-corpus-priv.h

Source group: `group-004735-29d497b752a2`
Grouped report: `Docs/researches/groups/group-004735-29d497b752a2_research.md`

## `sources/libabigail/src/abg-corpus-priv.h`
Purpose: private storage and helper logic for corpus export filtering, symbol-ID indexing, and type/scope lookup maintenance.

- Main private type is `corpus::exported_decls_builder::priv`, which owns:
  - references to exported function/variable vectors,
  - lazily compiled suppress/keep regex lists,
  - ID-to-function / ID-to-variable maps keyed by `interned_string`,
  - symbol-ID allowlists.
- Export inclusion rules are explicit and layered:
  - symbol must be public,
  - pass symbol-ID keep filtering,
  - not match suppress regex,
  - match keep regex when keep lists are non-empty.
- Duplicate handling is deliberate:
  - functions are deduped by ID plus qualified name, with an alternate path using pretty representation for alias collisions,
  - variables are deduped by ID plus qualified name.
- `corpus::priv` stores the broader corpus state: format versions, `environment`, group membership, regex/symbol filters, path/soname/architecture, translation units, exported/undefined decl collections, symbol-table handle, type maps, and multiple lazily built symbol caches.
- Dependencies: IR types from `abg-ir.h`, interned strings, regex compilation/matching, smart-pointer utilities, and symbol-table abstractions.
- Integration role: this header is the hidden policy/mechanics layer used by `abg-corpus.cc` to build exported ABI surfaces and by readers to populate corpora.
- Risks:
  - In `add_fn_to_id_fns_map` and `add_var_to_id_vars_map`, alias processing computes `sym_id` but indexes/inserts with `fn_id`/`var_id` again; alias IDs appear not to be recorded under their own keys.
  - Compiled regex caches are only populated once; mutating the underlying string lists afterward leaves stale compiled filters.
  - Many caches are mutable and lazily built, so thread-safety is not evident.
- Study notes: the most important paths are `keep_wrt_*` filtering helpers and the ID maps, because later lookup/reporting behavior depends on them.

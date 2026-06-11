# Research: sources/libabigail/src/abg-default-reporter.cc

Source group: `group-004735-29d497b752a2`
Grouped report: `Docs/researches/groups/group-004735-29d497b752a2_research.md`

## `sources/libabigail/src/abg-default-reporter.cc`
Purpose: implements the default textual ABI-diff reporter for corpora, types, functions, variables, and symbols.

- Central policy method: `default_reporter::diff_has_net_changes(const corpus_diff*)` decides whether a corpus diff contains unsuppressed changes worth treating as net ABI changes.
- The file is organized as many overloads of `report(...)` for diff node types such as:
  - `type_decl_diff`, `enum_diff`, `typedef_diff`,
  - `qualified_type_diff`, `pointer_diff`, `reference_diff`,
  - `function_type_diff`, `function_decl_diff`, `var_diff`,
  - `class_diff`, `union_diff`, `scope_diff`,
  - `translation_unit_diff`, `corpus_diff`.
- Reporting behavior depends heavily on diff metadata and context:
  - `to_be_reported()`
  - suppression/filtering state
  - allowed categories like `TYPE_DECL_ONLY_DEF_CHANGE_CATEGORY`, `ACCESS_CHANGE_CATEGORY`, `NON_VIRT_MEM_FUN_CHANGE_CATEGORY`
  - presentation toggles such as stats-only, leaf-only, symbol/linkage display.
- Dependencies: comparison internals/private reporter helpers, diff context/filtering utilities, IR pretty-printers, symbol alias reporting, and vtable/member introspection helpers.
- Integration role: final human-facing serialization layer over the diff graph produced elsewhere; it turns structural diff objects into ABI review output.
- Risks:
  - correctness depends on many helper predicates/macros outside this file; the code is report-policy-heavy and easy to desynchronize from diff categorization.
  - Re-entrancy/duplication control relies on “being reported / reported once” bookkeeping macros; subtle cycles or missed flags would affect output stability.
  - Output formatting is complex and branchy, so suppressed vs redundant vs leaf-only interactions are a likely maintenance hotspot.
- Study notes: start with `report(const corpus_diff&)`, then drill into `function_decl_diff`, `var_diff`, and `class_diff`; those paths cover most user-visible ABI reports.

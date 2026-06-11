# Research: sources/libabigail/src/abg-comp-filter.cc

Source group: `group-004734-b7c96be65bc4`
Grouped report: `Docs/researches/groups/group-004734-b7c96be65bc4_research.md`

## `sources/libabigail/src/abg-comp-filter.cc`
- Purpose: implements diff-tree filtering/categorization logic for ABI comparisons, separating “harmless” changes from “harmful” ones and tagging diff nodes with `diff_category` bits.
- Important symbols: overloaded `apply_filter`; many local predicates such as `type_size_changed_with_impact`, `has_offset_changes`, `class_diff_has_only_harmless_changes`, `has_harmful_enum_change`, `has_void_ptr_to_ptr_change`, `type_diff_has_typedef_cv_qual_change_only`; core categorization functions `categorize_harmless_diff_node`, `categorize_harmful_diff_node`, and visitor `harmless_harmful_filter::visit/visit_end`.
- Dependencies/integration: relies on the comparison diff hierarchy, IR helpers, symbol metadata, and canonical-diff traversal semantics. Integration-wise, this is the policy layer that annotates diff nodes before reporting/stat collection, including propagation to canonical diff nodes.
- Risks/study notes: behavior is heuristic-heavy and encodes ABI policy choices, not just structural comparison. Many cases are intentionally special-cased: decl-only types, anonymous members/types, enum-to-int compatibility, fake-vs-real flexible array members, benign unknown-size arrays, cv-only changes, virtual offset changes. Because categories are accumulated during traversal and mirrored onto canonical nodes, subtle changes here can affect filtering, diagnostics, and statistics across the whole comparison pipeline.

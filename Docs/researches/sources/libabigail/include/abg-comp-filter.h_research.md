# Research: sources/libabigail/include/abg-comp-filter.h

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/include/abg-comp-filter.h`
- Purpose: declarations for diff-tree classification/filtering helpers layered on top of the comparison engine.
- Important symbols: many predicate helpers (`has_harmless_name_change`, `has_void_ptr_to_ptr_change`, `has_fn_return_or_parm_harmful_change`, etc.); filter hierarchy (`filter_base`, `harmless_filter`, `harmless_harmful_filter`); `apply_filter` overloads.
- Dependencies: `abg-comparison.h` types such as `diff`, `diff_context_sptr`, `class_or_union`, `function_decl_diff`.
- Integration role: provides reusable semantic categorization passes that mark diff nodes as harmless/harmful before reporting or suppression.
- Risks: API surface is broad and predicate semantics are subtle; correctness depends on consistent interaction with `diff_category` propagation in the comparison engine.
- Study notes: start from the filter classes, then treat the free predicate functions as domain rules used by those visitors.

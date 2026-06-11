# Research: sources/libabigail/include/abg-comparison.h

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/include/abg-comparison.h`
- Purpose: the core public API for representing, traversing, categorizing, filtering, and reporting ABI diffs between libabigail IR objects and corpora.
- Important symbols: `diff_context`, `diff`, `corpus_diff`, many typed diff nodes (`var_diff`, `pointer_diff`, `class_diff`, `function_decl_diff`, etc.), `diff_category`, `diff_node_visitor`, and numerous `compute_diff(...)` overloads.
- Dependencies: `abg-corpus.h`, `abg-diff-utils.h`, `abg-reporter.h`, `abg-suppression.h`, plus the IR types transitively included from corpus headers.
- Integration role: this is the comparison subsystem contract; readers build corpora, then clients compute diff trees, apply suppressions/filters, and emit reports or stats through this API.
- Risks: extremely large header with many forward declarations and ownership conventions; visible enum issue: `HAS_DESCENDANT_WITH_ALLOWED_CHANGE_CATEGORY` and `HAS_PARENT_WITH_ALLOWED_CHANGE_CATEGORY` both use `1 << 26`, causing category-bit aliasing.
- Study notes: understand it in layers: `diff_category`/visitor primitives, `diff_context`, typed diff-node taxonomy, then `corpus_diff` aggregation/reporting; `compute_diff` overloads are the main entry points.

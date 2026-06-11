# Research: sources/libabigail/src/abg-comparison.cc

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/libabigail/src/abg-comparison.cc`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/libabigail/src/abg-comparison.cc/chunk-ad8876c7af8a-00001-of-00002_research.md` |
| 2 | 262144-453374 | `Docs/researches/chunks/sources/libabigail/src/abg-comparison.cc/chunk-ad8876c7af8a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ad8876c7af8a-00001-of-00002`

## `sources/libabigail/src/abg-comparison.cc`

Visible chunk implements much of libabigail’s ABI diff engine in `abigail::comparison`. It defines the core diff graph model, canonical diff caching, traversal, filtering/suppression, category handling, and many concrete diff node implementations for ABI IR objects.

**Purpose and role:**  
This file compares libabigail IR entities and builds a graph of `diff` nodes representing ABI changes. The graph is later traversed, filtered, categorized, and reported through reporter objects. The visible code is central ABI-comparison infrastructure, not just formatting.

**Important symbols and configuration:**

- `diff_context`: owns comparison state: canonical diff cache, live diff retention, visited-node tracking, filters, suppressions, category policy, reporting flags, output streams, and corpus links.
- `diff`: base graph node with first/second subjects, parent/children links, canonical diff pointer, traversal state, category state, suppression/filter checks, and reporter dispatch.
- `type_diff_base` / `decl_diff_base`: base classes for type and declaration diffs.
- Concrete visible diff nodes include `distinct_diff`, `var_diff`, `pointer_diff`, `reference_diff`, `ptr_to_mbr_diff`, `qualified_type_diff`, `subrange_diff`, `array_diff`, `enum_diff`, `class_or_union_diff`, `class_diff`, `base_diff`, `union_diff`, `scope_diff`, `fn_parm_diff`, `function_type_diff`, `function_decl_diff`, `type_decl_diff`, `typedef_diff`, and the start of `translation_unit_diff`.
- `compute_diff(...)` overloads dispatch by IR kind and create canonicalized diff nodes.
- `try_to_diff<T>` handles type-specific dispatch; `class_decl` has a specialization that resolves declaration-only classes to definitions when possible.
- `diff_category` bit operators and helpers define harmless/harmful category sets and stream serialization.
- Sorting helpers normalize report order for enumerators, variables, functions, data members, ELF symbols, base specs, parameter diffs, and general diff maps.

**Dependencies:**  
The file depends heavily on libabigail private/internal headers:

- `abg-comparison-priv.h` for private data structures and diff declarations.
- `abg-reporter-priv.h` for `default_reporter`, `leaf_reporter`, and report dispatch.
- `abg-tools-utils.h` for logging timers.
- IR types and helpers visible by use: `decl_base`, `type_base`, `class_decl`, `union_decl`, `enum_type_decl`, `function_decl`, `var_decl`, `elf_symbol`, `translation_unit`, `corpus`, `equals`, `is_type`, `is_decl`, `is_var_decl`, `is_function_decl`, etc.
- Uses `edit_script`, `deletion`, and `insertion` to convert low-level sequence diffs into higher-level added/deleted/changed lookup tables.

**Integration behavior:**  
Diff construction usually computes child diffs first, then creates the node and calls `ctxt->initialize_canonical_diff(...)`. Child graph links are added lazily through `finish_diff_type()` and `chain_into_hierarchy()`. Children are stored as raw `diff*`, while ownership/lifetime is retained by `diff_context::keep_diff_alive`, avoiding reference cycles.

Filtering flows through `diff_context::maybe_apply_filters`, which applies registered filters and propagates categories. Reporting is delegated to `context()->get_reporter()->report(...)`, with reporter type selected by `show_leaf_changes_only()` unless explicitly set.

**ABI-specific logic:**  
The code considers C++ ABI details such as virtual member functions, base layout, anonymous data members, vtable-relevant virtual destructors, ELF symbol presence, linkage names, and symbols unreferenced by debug info. Class and union diffs build lookup tables for data member changes, base changes, virtual member function changes, and anonymous-data-member replacement patterns.

**Risks and sharp edges visible in this chunk:**

- `is_diff_of_global_decls` assigns both `first` and `second` from `d->first_subject()`, which looks suspicious in the visible code.
- `array_diff::compute_diff` compares `first->get_subranges().size()` to itself, likely intended to compare first vs. second.
- Several places rely on `ABG_ASSERT`; release behavior depends on assert configuration.
- `diff_context::add_suppressions` does not clear direct/negated suppression caches, unlike `suppressions()` and `add_suppression`.
- Canonical diff and shared `priv_` optimizations reduce memory but make object lifetime and mutation discipline important.
- `SKIP_MEM_FN_IF_VIRTUALITY_DISALLOWED` uses `allowed_category | CATEGORY` in conditions; bitwise OR there may be questionable if the intent is membership testing.

**Study notes:**  
Read this file as a graph builder plus policy engine. The key mental model is: `compute_diff` creates typed nodes, `diff_context` canonicalizes and owns state, `chain_into_hierarchy` exposes typed child relationships as generic graph edges, filters assign categories, and reporters serialize the resulting graph. The visible chunk is partial; later parts likely complete translation-unit and corpus-level comparison/reporting.

### Chunk 2: `chunk-ad8876c7af8a-00002-of-00002`

## `sources/libabigail/src/abg-comparison.cc`

**Purpose:** This chunk implements major ABI comparison machinery for libabigail: translation unit diffs, corpus-level diffs, diff statistics, suppression/filter application, leaf-change collection, redundancy/category propagation, diff traversal/printing, and helper predicates for recognizing specific diff shapes.

**Important symbols/configuration:**
- `compute_diff(translation_unit_sptr, ...)` builds a `translation_unit_diff`, compares global scopes, and initializes canonical diff state.
- `diff_maps` stores leaf diff nodes by kind: basic type, enum, class, union, typedef, array, reference, function type/decl, var decl, distinct, and function parameter diffs. It also maps diff nodes to impacted public interfaces.
- `corpus_diff::diff_stats` tracks added/removed/changed functions, variables, unreferenced ELF symbols, leaf changes, incompatible changes, and unreachable type changes, with “filtered out” and “net” variants.
- `corpus_diff::priv::compare_fns_vars_and_ensure_lookup_tables_populated()` classifies functions/variables as added, deleted, or changed using hash maps keyed by function ID or variable ID.
- `compute_unreferenced_symbol_set_diff()` performs hash-based added/deleted detection for unreferenced ELF function/variable symbols.
- `apply_suppressions`, `suppression_categorization_visitor`, `category_propagation_visitor`, and `redundancy_marking_visitor` implement reporting categorization.
- `leaf_diff_node_marker_visitor` collects local, reportable leaf changes when `show_leaf_changes_only()` is enabled.
- `diff_node_visitor` provides the base traversal interface with overloads for each diff node type.

**Dependencies visible in the chunk:**
- ABI IR types: `corpus`, `translation_unit`, `scope_decl`, `function_decl`, `var_decl`, `type_base`, `elf_symbol`.
- Diff node types: `diff`, `scope_diff`, `corpus_diff`, `function_decl_diff`, `var_diff`, `enum_diff`, `class_diff`, `typedef_diff`, etc.
- Context/reporting/filtering: `diff_context`, `filtering::*`, suppressions, reporters, category bitmaps.
- STL containers and utilities: `unordered_map`, `vector`, maps, sets, smart pointers, streams.
- ABI-specific utility functions: pretty representations, symbol lookup, sorting maps, `compute_diff`, `diff_utils::compute_diff`.

**Integration role:** `corpus_diff` is the central object connecting raw ABI corpora to user-facing reports. It computes lookup tables, applies suppressions and filters, marks leaf diffs, calculates summary statistics, answers compatibility queries, and delegates final rendering to the configured reporter.

**Risks and edge cases:**
- Hash-based function diffing overwrites duplicate function IDs; variable handling explicitly tolerates duplicate static member variables, but function duplicates are not similarly guarded in this chunk.
- Several net counters subtract filtered counts and rely on `ABG_ASSERT` for invariants; bad suppression accounting can underflow in non-asserting builds.
- Filtering changes semantics: hidden context flags like `show_deleted_fns`, `show_added_vars`, `show_symbols_unreferenced_by_debug_info`, and `show_leaf_changes_only` directly affect reported stats.
- Unreferenced symbol handling has special logic for default-versioned symbols versus unversioned symbols; versioning mistakes could misclassify additions.
- Redundancy marking is subtle and stateful through `diff_context` visited-node tracking; traversal policy changes must preserve visited-state restoration.
- Leaf-diff collection intentionally excludes many local changes, including pointer/reference/typedef/array/parameter-only diffs, anonymous type diffs, declaration-only changes, and some name changes.

**Study notes:**
- Read this chunk around three passes: diff construction, suppression/filter categorization, then reporting/statistics.
- The hash-based comparison comments are important: this code avoids previous quadratic Myers-diff behavior for large corpora.
- Compatibility is not just “has changes”; `has_incompatible_changes()` combines soname/architecture changes, removals, harmful function/variable changes, unreferenced symbol removals, and harmful unreachable type changes after filters/suppressions run.
- Traversal depends on canonical diff equivalence classes; category propagation often updates both the current node and its canonical representative.

# Research: sources/libabigail/include/abg-suppression.h

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/include/abg-suppression.h`
Purpose: defines the suppression subsystem used to ignore selected ABI diffs, symbols, files, or types based on INI-configured rules.

Important symbols/configuration:
- `suppr::suppression_base` is the root abstraction. It stores labeling plus filename/SONAME matching properties and exposes `suppresses_diff`.
- `read_suppressions(...)` loads suppression specs from stream or file.
- `negated_suppression_base` marks inverse-match semantics; helpers `is_negated_suppression(...)` expose runtime classification.
- `type_suppression` is the richest rule type. It filters by type name/regex, type kind, reach kind, size-change flag, member names, source locations, changed enumerators, and flexible-array-member conversion strictness.
- `type_suppression::insertion_range` and its `boundary` variants model offset ranges for member insertions, including integer, function-call-expression, and named boundaries.
- `negated_type_suppression` inverts `type_suppression` logic.
- `function_suppression` filters function diffs/symbols by names, regexes, return type, parameter specs, symbol version, aliases, and `change_kind` bitmask.
- `variable_suppression` does the same for variables, with its own `change_kind`.
- `file_suppression` is for excluding files from loading, not just suppressing reported diffs.
- Free functions such as `suppression_matches_*`, `is_*_suppressed`, and `suppression_can_match` tie rules to frontend state (`fe_iface`).

Dependencies:
- Directly depends on `abg-ini.h` and `abg-ir.h`.
- Uses IR types such as `type_base_sptr`, `function_decl`, `var_decl`, `scope_decl`, `elf_symbol`, `class_or_union`, `location`, and diff context.
- Uses POSIX-style regex wrappers via `regex::regex_t_sptr` and parsed INI expressions via `ini::function_call_expr_sptr`.

Integration role:
- Central policy layer between frontend-loaded ABI artifacts and reporting/comparison.
- Supports both report-time suppression (`suppresses_diff`) and load-time pruning (`file_suppression`, `get_drops_artifact_from_ir`).
- The API suggests suppressions are reused across multiple tools and readers via `fe_iface`.

Risks:
- This is a high-complexity API with many orthogonal filters and multiple ownership-bearing `priv_` PIMPLs.
- Multiple inheritance in `negated_type_suppression` complicates reasoning about semantics and destruction.
- Bitmask enums use plain enums, not scoped enums; operator misuse is easier.
- Several setters/getters expose mutable containers directly, so invariants may rely on implementation-side validation.
- Matching behavior is regex-heavy and likely performance-sensitive on large corpora.

Study notes:
- This header is a core “policy language” for libabigail. Start by mapping the lifecycle: parse INI -> build suppression objects -> frontend matching -> diff/report filtering.
- The `insertion_range` machinery is ABI-layout-specific and worth studying with corresponding implementation/tests.
- Distinguish “match by name” from “match by symbol” and “match by type/location”; the API keeps these concerns separate.

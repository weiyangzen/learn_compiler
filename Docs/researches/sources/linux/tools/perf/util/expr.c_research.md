# Research: sources/linux/tools/perf/util/expr.c

## Purpose
`expr.c` implements the runtime support for perf metric expressions. It owns expression parse contexts, maps metric IDs to values or metric references, invokes the flex/bison parser, resolves nested metric references, evaluates literals, and discovers which event IDs an expression needs.

## Important APIs and Data Structures
- `struct expr_id_data` stores either a concrete value with `source_count`, a reference to another metric expression, or a computed reference value.
- `ids__new`, `ids__insert`, `ids__union`, and `ids__free` manage ID sets using `struct hashmap`.
- `expr__ctx_new`, `expr__ctx_clear`, and `expr__ctx_free` manage `struct expr_parse_ctx`.
- `expr__add_id`, `expr__add_id_val`, `expr__add_id_val_source_count`, `expr__add_ref`, `expr__get_id`, `expr__resolve_id`, and `expr__del_id` manage identifiers.
- `expr__parse` evaluates an expression; `expr__find_ids` parses in ID-discovery mode.
- Literal/event helpers include `expr__get_literal`, `expr__has_event`, and `expr__strcmp_cpuid_str`.

## Control Flow
Callers create a context, add known event values and metric references, then call `expr__parse`. Internally `__expr__parse` creates a reentrant scanner with `expr_lex_init_extra`, scans the expression string, invokes `expr_parse`, then destroys scanner buffers. ID resolution either returns a stored value or recursively parses referenced metric expressions, marking references as in-progress/computed. In discovery mode, the parser returns the union of IDs needed by non-constant expression paths.

## Dependencies
The file depends on generated parser headers from `expr.l` and `expr.y`, the local `hashmap`, metricgroup definitions, evlist parsing for `has_event`, tool PMU literal reads, CPU ID helpers, PMU/header helpers, Linux error helpers, and math functions for `NAN`.

## Integration Points
Perf stat metric code uses this layer to evaluate metric formulas and determine prerequisite events. `has_event` integrates expression evaluation with parse-events by checking whether a named event can be parsed. Tool PMU literals let formulas include runtime values such as tool-provided counters.

## Risks
Memory ownership is split between hashmap keys/values and parser-allocated strings; missing frees can leak, while freeing static metric reference strings would be wrong. Recursive metric references need the `EXPR_ID_DATA__REF_VALUE` state to avoid recomputation but may still be sensitive to cycles or failed parses. ID-discovery semantics rely on `NAN` as a bottom value, so math changes must preserve that convention.

## Test and Build Signals
Build requires generated flex/bison outputs. Useful tests include metric expression arithmetic, conditional ID discovery, nested metric references, source-count aggregation, literal evaluation, `has_event`, CPUID string comparisons, and parse error conversion to `-EINVAL`.

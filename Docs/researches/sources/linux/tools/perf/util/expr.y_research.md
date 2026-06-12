# Research: sources/linux/tools/perf/util/expr.y

## Purpose
`expr.y` is the bison grammar for perf metric expressions. It evaluates formulas and, in a separate mode, computes the set of event IDs needed to evaluate non-constant parts of a metric.

## Important APIs and Data Structures
- `%union` carries numeric values, strings, and `struct ids`, which combines an ID hashmap with a current value.
- `BOTTOM` is represented by `NAN` during ID discovery to mean a non-constant value that could depend on events.
- Helper functions/macros include `expr_error`, `is_const`, `union_expr`, `handle_id`, and `BINARY_OP`.
- Grammar supports arithmetic, comparisons, logical `|`, `&`, `^`, unary negation, `min`, `max`, `d_ratio`, ternary-like `expr if expr else if_expr`, literals, `source_count(ID)`, `has_event(ID)`, and `strcmp_cpuid_str(ID)`.

## Control Flow
The parser starts at `if_expr`. In evaluation mode, identifiers are resolved through `expr__resolve_id`, and arithmetic produces concrete doubles or `NAN` on invalid inputs such as unknown IDs. In ID-discovery mode, constants stay constant, while non-constant identifiers contribute singleton ID sets; operators either fold constants or union ID sets. Conditional expressions try to avoid unnecessary IDs when the condition is constant or both branches have the same constant value.

## Dependencies
The grammar depends on bison pure-parser support, the flex scanner function `expr_lex`, expression context APIs from `expr.h`, hashmap ID-set helpers, math classification, assertions, and perf debug logging.

## Integration Points
`expr.c` invokes the generated `expr_parse` for both `expr__parse` and `expr__find_ids`. Metricgroup/stat code depends on these grammar semantics to decide which events to schedule and how to compute metric values from counts.

## Risks
ID discovery is intentionally not the same as full evaluation; incorrect constant folding can either miss required events or schedule unnecessary ones. Division and modulo by zero have different behaviors (`/` yields `NAN`, `%` aborts parsing). The grammar treats logical operators numerically through zero/non-zero classification, so changes must preserve existing metric formula semantics.

## Test and Build Signals
Bison generation must succeed. Tests should cover arithmetic precedence, conditionals, short-circuit-like ID discovery, divide-by-zero handling, `d_ratio`, source counts, event existence checks, CPUID checks, and parser error paths.

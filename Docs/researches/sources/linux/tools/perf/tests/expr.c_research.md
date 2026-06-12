# Research: sources/linux/tools/perf/tests/expr.c

## Purpose
This file tests perf's expression parser and expression identifier discovery. It covers arithmetic, conditionals, logical short-circuiting, topology constants, CPUID string matching, event existence checks, and identifier set union logic.

## Important APIs/data structures
The main data structure is `struct expr_parse_ctx`, especially its `ids` hashmap and runtime/system context fields. Important APIs include `expr__ctx_new()`, `expr__add_id_val()`, `expr__parse()`, `expr__find_ids()`, `ids__new()`, `ids__insert()`, `ids__union()`, `hashmap__size()`, `get_cpuid_allow_env_override()`, `smt_on()`, and `core_wide()`.

## Control flow
`test__expr()` first verifies `ids__union()` on empty, overlapping, and disjoint identifier sets. It then builds a parse context with `FOO` and `BAR`, evaluates a matrix of expressions, checks division-by-zero and parse-error behavior, clears and reuses the context for identifier discovery, validates short-circuit pruning, reads topology constants, handles `#system_tsc_freq`, compares escaped CPUID text, and tests `has_event()`.

## Dependencies
The test depends on util expression parsing, hashmaps, CPU topology, SMT detection, perf CPU maps, header CPUID helpers, math classification, and string escaping helpers.

## Integration points
The expression parser feeds metric computation and event selection. Identifier discovery determines which events must be measured for metric expressions, so short-circuit and conditional pruning are performance and correctness sensitive.

## Risks
Some assertions depend on host topology and CPUID behavior. `#system_tsc_freq` has architecture-specific expectations, especially x86 requiring support while non-Intel values may be zero. Floating-point comparisons use exact equality for values chosen to be stable in this parser.

## Test/build signals
Registered as `DEFINE_SUITE("Simple expression parser", expr)`. Build requires the expression parser and platform topology helpers. Failures indicate parser semantic regressions, identifier collection errors, or host constant handling problems.

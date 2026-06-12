# Research: sources/linux/scripts/kconfig/preprocess.c

## Purpose
`preprocess.c` implements Kconfig's make-like variable and function expansion for tokens and assignment values before grammar interpretation.

## Important APIs/Data Structures
It manages `env_list` for referenced environment variables, `variable_list` for user variables/functions, `struct function` entries for built-ins, and `struct variable` with flavor and recursion count. Public APIs are `env_write_dep()`, `variable_add()`, `variable_all_del()`, `expand_dollar()`, and `expand_one_token()`.

## Control Flow
Expansion starts in `__expand_string()`, which copies literal text and delegates `$(` clauses to `expand_dollar_with_args()`. `eval_clause()` splits a clause on top-level commas, expands the callee and arguments, resolves positional function arguments, then tries user variables, built-in functions, and finally environment variables. Simple variables expand at assignment time; recursive variables expand at use time. `env_write_dep()` emits make dependency checks for every environment variable consumed during parsing.

## Dependencies
It uses Kconfig globals `cur_filename` and `yylineno`, list helpers, allocation helpers, `struct gstr`, and libc `popen()` for the `shell` function.

## Integration Points
The lexer/parser call `expand_one_token()` and `variable_add()` while reading Kconfig files. Generated dependency text is appended to `autoconf_cmd` in `conf_parse()`.

## Risks
`shell` reads at most one 4096-byte chunk and replaces embedded newlines with spaces. Recursive expansion is guarded by per-variable counters and a depth ceiling, but complex variable graphs can still be hard to diagnose. Comma and parenthesis parsing depends on balanced nesting.

## Test/Build Signals
The preprocess tests cover built-in functions, circular expansion, escaping, simple/recursive variables, append semantics, argument substitution, and expected stdout/stderr.

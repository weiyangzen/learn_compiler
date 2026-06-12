# Research: sources/linux/tools/testing/selftests/bpf/bpf_arena_strsearch.h

## Purpose
Provides arena-aware string length and shell-style glob matching helpers for BPF programs.

## Important APIs/data structures
Exports `bpf_arena_strlen()` and `glob_match(pat, str)` using `char __arena *` arguments and `__arg_arena` annotations.

## Control flow
`bpf_arena_strlen` scans to nul with `cond_break`. `glob_match` performs non-recursive token matching for literals, `?`, `*`, bracket classes, escapes, and single-level backtracking to the previous `*`.

## Dependencies
Includes `bpf_arena_common.h` and relies on `cond_break` loop control support for verifier-friendly loops.

## Integration points
Intended for arena-resident strings in selftest BPF programs, especially pattern matching against many candidate strings.

## Risks
Runtime can be quadratic in pattern and string length. It intentionally does not implement shell path special-casing and supports `!` but not regex-style `^` for class negation.

## Test/build signals
Successful BPF compilation and matching behavior equivalent to simple `fnmatch` use cases are the primary signals.

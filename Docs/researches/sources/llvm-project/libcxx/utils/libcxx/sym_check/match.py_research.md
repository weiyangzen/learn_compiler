# Research: sources/llvm-project/libcxx/utils/libcxx/sym_check/match.py

## Purpose
This module finds symbols whose names match configured regular expressions and formats a small report.

## Important APIs and Data Structures
`find_matching_symbols(symbol_list, regex_str)` returns matching symbol dictionaries. `find_and_report_matching(symbol_list, regex_list)` returns a `(found_count, report)` tuple. Symbols are dictionaries with a `name` key.

## Control Flow
For each regex string, `find_and_report_matching()` calls `find_matching_symbols()`, adds either a no-match line or one `MATCHES` line per symbol, and increments the match count. `find_matching_symbols()` compiles the regex and applies `regex.match()` to each symbol name.

## Dependencies
It only imports Python `re`.

## Integration Points
ABI scripts can use this module for exclusion diagnostics, forbidden symbol checks, or focused symbol queries over lists produced by `extract` or `util.read_syms_from_file()`.

## Risks
`regex.match()` anchors at the beginning of the name, which differs from substring search. Invalid regex strings raise `re.error`. The module assumes every symbol has a `name` key.

## Test/Build Signals
Simple symbol-list tests should verify match counts and report text for matching and non-matching regexes. In CI, expected zero matches for forbidden-symbol patterns is the main signal.

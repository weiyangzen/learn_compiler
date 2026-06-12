# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_regex.h

## Purpose
Provides debugging and verification helpers for `<regex>` tests, including regex compilation sanity checks and wrappers that cross-check multiple executor policies for `regex_match` and `regex_search`.

## Important APIs/data structures
- Type aliases: `regex_type`, `flag_type`, `match_flag_type`, `error_type`, `size_type`, `string_type`.
- Marker `regex_expected_fail`.
- `regex_error_internal` sentinel and `regex_error_codes[]` string table.
- Logging helper `show_regex_error_codes()`.
- `regex_sanity_check(...)`.
- `regex_match_debug(...)` overload set.
- `regex_search_debug(...)` overload set.

## Control flow
- `regex_sanity_check` attempts to compile a regex, logs mark counts on success, and on failure logs diagnostic details, optionally verifies the expected `regex_error::code`, and rethrows.
- `regex_match_debug` and `regex_search_debug` call the internal `std::__detail::__regex_algo_impl` twice: once with automatic executor selection and once with the alternate executor policy. They compare both boolean results and match-result objects, throwing if the two engines disagree.
- Overload sets forward from iterator pairs, C strings, and `std::basic_string`.

## Dependencies
- `<regex>`, `<stdexcept>`, `<iostream>`.
- Relies on libstdc++ internal namespace `std::__detail` and `_RegexExecutorPolicy`.

## Integration points
- Used by regex regression tests that need stronger diagnostics or to catch discrepancies between executor implementations.
- The debug wrappers are particularly relevant for patterns without back-references, where multiple execution strategies should agree.

## Risks
- Depends on nonstandard internal regex implementation APIs, so it is tightly bound to libstdc++ internals.
- Throws generic `std::exception` on engine disagreement, which can limit failure specificity unless surrounding tests add context.
- Diagnostic output goes to `std::cout`, which may be noisy in automated runs.

## Test/build signals
- Both compile-time and runtime integration are straightforward, but the substantive value is in runtime cross-checking.
- Presence of explicit internal executor comparisons signals the regex subsystem has multiple code paths whose equivalence is under active test.

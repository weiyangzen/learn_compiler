# Research: sources/gcc/libstdc++-v3/include/bits/regex_constants.h

## Purpose
This header defines the flag types and named constants that configure regex compilation, matching, and replacement behavior. It is the option vocabulary shared across the entire `<regex>` subsystem.

## Important APIs and Data Structures
- `std::regex_constants::syntax_option_type` is a bitmask enum for regex grammar and compilation options.
- Named syntax flags include `icase`, `nosubs`, `optimize`, `collate`, and the grammar selectors `ECMAScript`, `basic`, `extended`, `awk`, `grep`, `egrep`.
- Extension or newer flags include `multiline`, internal alias `__multiline`, and internal complexity-control flag `__polynomial`.
- `std::regex_constants::match_flag_type` is a bitmask enum for search/match/replace rules.
- Named match flags include `match_not_bol`, `match_not_eol`, `match_not_bow`, `match_not_eow`, `match_any`, `match_not_null`, `match_continuous`, `match_prev_avail`, `format_sed`, `format_no_copy`, and `format_first_only`.
- Bitwise operators and compound-assignment operators are defined for both flag types.

## Control Flow
- There is no runtime algorithm here; the logic is in how downstream code interprets flag combinations.
- Syntax flags select exactly one grammar family plus optional modifiers.
- Match and format flags alter executor boundary handling, search behavior, and replacement formatting rules.
- The overloaded bitwise operators make the enums behave like standard bitmask types while preserving type safety.

## Dependencies
- This header is largely self-contained inside namespace `std::regex_constants`.
- It assumes surrounding `<regex>` machinery will consume the flags but does not itself pull in scanner/compiler/executor code.

## Integration Points
- `_Compiler` validates grammar combinations using these syntax flags.
- `_Scanner` uses grammar flags to choose special-character and escape tables.
- `_Executor` checks match flags such as `match_prev_avail`, `match_not_bol`, and `match_not_eol`.
- Replacement logic in `regex_replace` and `match_results::format` depends on `format_*` flags from this file.

## Risks
- The grammar flags are semantically constrained: code should provide exactly one of the main grammar selectors, and conflicting combinations are treated as errors by the compiler layer.
- Internal extensions `__polynomial` and `__multiline` are not standard surface APIs, so external code relying on them can become portability-sensitive.
- Replacement-format behavior differs materially between default ECMAScript-style formatting and `format_sed`.

## Test and Build Signals
- `multiline` is only exposed in C++17-or-later or non-strict modes, which creates standard-mode coverage requirements.
- Since these are bitmask enums, tests should verify both individual constants and operator combinations.
- This file is declarative, but it is central to interpreting behavior elsewhere, so end-to-end regex tests effectively validate it.

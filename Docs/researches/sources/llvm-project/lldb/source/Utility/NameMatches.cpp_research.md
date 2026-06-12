# Research: sources/llvm-project/lldb/source/Utility/NameMatches.cpp

## Purpose
`NameMatches.cpp` implements a common name-matching predicate for exact, contains, starts-with, ends-with, and regular-expression matching modes.

## Important APIs/data structures
The main API is `lldb_private::NameMatches(llvm::StringRef name, NameMatch match_type, llvm::StringRef match)`. It consumes the `NameMatch` enum and uses `RegularExpression` for regex matching.

## Control flow
The function switches on `match_type`. It returns true for requested empty/no-match behavior where defined, performs string equality or substring/prefix/suffix checks for simple modes, and constructs/executes a `RegularExpression` for regex mode.

## Dependencies
The file depends on `NameMatches.h`, `RegularExpression.h`, and LLVM `StringRef`.

## Integration points
Symbol lookup, breakpoint resolution, command filtering, and user-facing search features can call this helper for consistent name matching semantics.

## Risks
Regex construction per call can be costly in hot search paths. Matching semantics around empty strings and invalid regexes must remain consistent with user expectations. Case sensitivity is not handled here unless encoded in the regex or caller logic.

## Test/build signals
`NameMatches.cpp` is built into `lldbUtility`. Tests should cover every `NameMatch` mode, empty names/patterns, invalid regex patterns, and regex versus literal matching differences.

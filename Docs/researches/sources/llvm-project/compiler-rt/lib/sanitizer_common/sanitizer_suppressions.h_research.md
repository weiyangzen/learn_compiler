# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_suppressions.h

## Purpose
Declares parsing and matching support for sanitizer suppression rules.

## Important APIs/Data Structures
- `Suppression` stores type, template string, matched flag, and hit count.
- `SuppressionContext` owns accepted suppression types and parsed suppressions.
- Public methods parse from file/string, match strings, query counts/types, and collect matched suppressions.

## Control Flow
A sanitizer creates a context with supported types, parses suppression text, and calls `Match` with candidate strings and suppression type during reporting or interception.

## Dependencies
Depends on sanitizer common vector/string allocation support and the implementation file for wildcard matching and file loading.

## Integration Points
Used by sanitizer-specific suppression mechanisms to silence known reports by function, module, interceptor, or tool-defined type.

## Risks
Supported-type validation is runtime-based. Matching semantics and malformed suppression handling must be consistent across tools.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Suppression tests should cover file parsing, relative paths, comments, malformed lines, unsupported types, wildcard matching, and matched-count reporting.

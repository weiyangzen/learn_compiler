# Research: sources/llvm-project/lldb/include/lldb/Utility/NameMatches.h

## Purpose
`NameMatches.h` centralizes common name-matching modes used by LLDB process, symbol, and command filtering code.

## Important APIs/Data Structures
`enum class NameMatch` defines matching modes: ignore, equals, contains, starts-with, ends-with, and regular expression. The function `NameMatches(llvm::StringRef name, NameMatch match_type, llvm::StringRef match)` performs the requested comparison.

## Control Flow
Callers choose a match mode, pass a candidate name and pattern, and receive a boolean result. The implementation is expected to short-circuit ignored matches and use regex handling for the regex mode.

## Dependencies
The header depends only on LLVM `StringRef`.

## Integration Points
`ProcessInstanceInfoMatch` uses this utility for process-name filters. Other LLDB lookup paths can use the same enum to present consistent UI semantics.

## Risks
Regex mode can fail or become expensive depending on the pattern. Case-sensitivity semantics are implicit and must match caller expectations. Empty match strings can behave differently across modes if not specified carefully.

## Test/Build Signals
Tests should cover every match mode, empty names/patterns, regex success/failure, and process-filter behavior through `ProcessInfo`. Build impact is modest but visible in filtering users.

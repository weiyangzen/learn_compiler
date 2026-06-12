# Research: sources/linux/include/linux/glob.h

## Purpose
This header declares a small glob-pattern matching helper for kernel strings. It exposes a boolean predicate for matching a pattern against a target string.

## Important APIs/Data Structures
The only public API is `bool glob_match(char const *pat, char const *str)`, marked `__pure` to indicate it has no relevant side effects and depends on its inputs.

## Control Flow
Callers pass a pattern and candidate string to `glob_match()` and receive true for a match or false otherwise. Pattern parsing and matching logic are implemented outside this header.

## Dependencies
The header depends on kernel boolean types and compiler annotations.

## Integration Points
Subsystems that need simple wildcard filtering can include this helper instead of open-coding pattern matching. Potential users include debug, tracing, configuration, or name-filter paths.

## Risks
The exact pattern grammar is not documented in this header, so callers must consult implementation behavior before relying on shell-like edge cases. The `__pure` annotation assumes no externally visible state affects the result.

## Test/Build Signals
Build signals are include and link success for `glob_match()`. Runtime signals include correct matching for literals, wildcard patterns, empty strings, and non-matching candidates.

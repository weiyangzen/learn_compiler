# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointResolverFileRegex.h

## Purpose
Declares a resolver that scans source text for lines matching a regular expression and sets breakpoints at matching source locations.

## Important APIs/Data Structures
`BreakpointResolverFileRegex` derives from `BreakpointResolver`. It stores a `RegularExpression m_regex`, `bool m_exact_match`, and an unordered set of function names used to limit matches. APIs include constructor, structured-data creation/serialization, `SearchCallback`, `GetDepth`, descriptions, `AddFunctionName`, `classof`, and `CopyForBreakpoint`.

## Control Flow
During compile-unit search, the resolver scans source lines for regex matches, optionally filters out comment-only matches in exact mode, limits by function name when provided, and adds breakpoint locations for matched line entries.

## Dependencies
Depends on `BreakpointResolver`, `RegularExpression`, `ConstString`, unordered sets, symbol contexts, and source-file access through LLDB core/symbol components.

## Integration Points
Used by regex source breakpoint commands and APIs. It produces normal `BreakpointLocation`s and participates in structured breakpoint persistence.

## Risks
Source availability, comment filtering, and regex cost can affect performance and correctness. Function-name limits must match the compile-unit/function context consistently.

## Test/Build Signals
Regex breakpoint tests should cover matches, nonmatches, exact/comment behavior, function-limited searches, and serialization.

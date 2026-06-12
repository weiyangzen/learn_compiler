# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointResolverName.h

## Purpose
Declares the resolver for function/symbol name breakpoints. It supports exact, glob, and regex matching across selected function-name kinds and languages.

## Important APIs/Data Structures
`BreakpointResolverName` derives from `BreakpointResolver`. It stores `std::vector<Module::LookupInfo> m_lookups`, optional `RegularExpression m_regex`, `Breakpoint::MatchType m_match_type`, `lldb::LanguageType m_language`, and `m_skip_prologue`. APIs include several constructors for single name, arrays, vectors, and regex, structured-data creation/serialization, `SearchCallback`, `GetDepth`, description/dump, `CopyForBreakpoint`, copy constructor, and `AddNameLookup`.

## Control Flow
The resolver requests function/symbol-level search, asks modules to find lookup matches, optionally filters by language/match type, adjusts for offsets and prologue skipping, and adds locations for matching code addresses.

## Dependencies
Depends on `BreakpointResolver`, `Breakpoint::MatchType`, `Module::LookupInfo`, language/function-name enums, `RegularExpression`, and module symbol lookup.

## Integration Points
Target APIs and commands for `breakpoint set --name`, regex function breakpoints, and language-aware function lookup create this resolver. It serializes via the base resolver structured-data scheme.

## Risks
Name matching can overmatch overloaded/symbol variants if the function-name mask is wrong. Prologue skipping and language-specific lookup can change final stop addresses. Regex construction and serialization must preserve user intent.

## Test/Build Signals
Function breakpoint tests, regex/glob tests, overload/language-specific lookup tests, skip-prologue tests, and resolver serialization tests apply.

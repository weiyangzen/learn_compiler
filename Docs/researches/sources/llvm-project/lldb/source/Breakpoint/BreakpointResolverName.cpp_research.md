# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointResolverName.cpp

## Purpose
This file implements LLDB's name-based breakpoint resolver. It converts user-supplied function names, symbol names, method-name variants, or regular expressions into concrete `BreakpointLocation` objects by searching each module selected by a `SearchFilter`.

## Important APIs/Data Structures
The central type is `BreakpointResolverName`, a `BreakpointResolver` subclass using `BreakpointResolver::NameResolver`. It stores `m_lookups` as `Module::LookupInfo` entries, `m_regex` for regex breakpoints, `m_match_type`, `m_language`, and `m_skip_prologue`. Structured-data persistence uses option keys for language, offset, skip-prologue, regex text, symbol-name array, and name-mask array.

## Control Flow
Constructors either compile a regex or call `AddNameLookup`. `AddNameLookup` expands the requested name into module lookup records and also asks language plugins for full-name method variants. `SearchCallback` searches the current module, optionally filters by compile unit and primary language, resolves each `SymbolContext` to an address, adjusts for prologue skipping, checks the search filter, and calls `AddLocation`. Serialization mirrors construction by writing either regex text or name/mask arrays.

## Dependencies
The resolver depends on `Module::FindFunctions`, `Language` plugins, `SymbolContextList`, `SearchFilter`, `Architecture::AdjustBreakpointAddress`, `Function`, `Symbol`, `Block`, `RegularExpression`, and LLDB logging/stream utilities.

## Integration Points
It is used by target breakpoint creation paths that set breakpoints by name or regex. It integrates with module symbol/function lookup, search-filter scoping, structured-data breakpoint save/restore, language-specific name canonicalization, and architecture-specific breakpoint address adjustment.

## Risks
Regex construction logs invalid patterns but still leaves resolver state to handle later. Structured-data restore is strict about missing offset, skip-prologue, names, and masks, so compatibility depends on those keys. Prologue skipping depends on debug info or architecture fallback. Language filtering intentionally accepts unknown-language symbols, which may preserve hits but can also admit ambiguous matches.

## Test/Build Signals
This file is compiled into `lldbBreakpoint` by the Breakpoint CMake file. Useful behavioral tests are LLDB breakpoint-by-name, regex breakpoint, language-qualified method breakpoint, inlined-function breakpoint, re-exported-symbol breakpoint, and breakpoint serialization/restore tests.

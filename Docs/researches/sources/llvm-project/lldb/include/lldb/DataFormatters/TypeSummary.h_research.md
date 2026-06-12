# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/TypeSummary.h

## Purpose
Defines summary providers that produce compact textual descriptions of `ValueObject` instances.

## Important APIs/Data Structures
`TypeSummaryOptions` stores language and capping policy. `TypeSummaryImpl` defines provider kind, flags for cascade/pointer/reference/children/value/one-liner/names/cache, pointer match depth, revision, `FormatObject`, `GetDescription`, and provider names. Implementations include string summaries, C++ callback summaries, script summaries, bytecode summaries, and internal/callback variants.

## Control Flow
Lookup selects a summary; `ValueObjectPrinter` calls `FormatObject` with summary options. String summaries parse `FormatEntity`, callbacks write to streams, scripts call interpreter hooks, and bytecode providers execute formatter bytecode.

## Dependencies
Uses `FormatEntity`, `Status`, `StructuredData`, `ValueObject`, `Stream`, LLVM memory buffers, and LLDB summary option enums.

## Integration Points
Type summary commands, named summaries, embedded formatter sections, scripting, and value printing all use these providers.

## Risks
Summary flags can hide children or values unexpectedly. Script/bytecode summaries must report errors without breaking value display, and non-cacheable summaries must bypass cache.

## Test/Build Signals
Tests should cover string substitution, C++ callbacks, script summaries, bytecode summaries, flag combinations, capping, provider descriptions, and formatter revisions.

# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/TypeCategory.h

## Purpose
Defines formatter categories: named groups of formats, summaries, filters, and synthetic children with enable state, language tags, and priority-tiered lookup.

## Important APIs/Data Structures
`TieredFormatterContainer` wraps exact, regex, and callback subcontainers while exposing flat indexing. `TypeCategoryImpl` owns tiered containers for type formats, summaries, filters, and synthetics. It provides add/delete/get/index/foreach/count/autocomplete APIs, language membership, enable position, category description, and `AnyMatches`.

## Control Flow
Formatters are added to a tier based on match type. Lookup checks tiers in priority order and applies candidate matching. Category enable position and language filtering influence `TypeCategoryMap` search order.

## Dependencies
Uses `FormatClasses`, `FormattersContainer`, `TypeFormat`, `TypeSummary`, `TypeSynthetic`, LLDB formatter enums, `CompletionRequest`, mutexes, and containers.

## Integration Points
`FormatManager` stores user/system/vector categories in `TypeCategoryMap`; data formatter commands manipulate `TypeCategoryImpl` instances.

## Risks
Flattened indexing must remain stable for scripting APIs while tiered lookup preserves exact-over-regex-over-callback priority. Filter and synthetic overlap is subtle because filters inherit synthetic behavior.

## Test/Build Signals
Tests should cover add/delete for each formatter kind, tier priority, flat indexing, language tags, enable position, autocomplete, and `AnyMatches`.

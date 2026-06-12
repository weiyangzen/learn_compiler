# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/TypeCategoryMap.h

## Purpose
Stores all formatter categories, their enabled order, and category lookup helpers.

## Important APIs/Data Structures
`TypeCategoryMap` maps `ConstString` category names to `TypeCategoryImplSP`, tracks enabled categories in priority positions, and defines callbacks for iteration. APIs include get/create, delete, clear, enable, disable, count/index retrieval, `ForEach`, templated formatter lookup, and `AnyMatches`.

## Control Flow
Category commands mutate the map and enabled order. Formatter lookup walks enabled categories in priority order and queries each category for matching implementations.

## Dependencies
Uses `TypeCategoryImpl`, `IFormatChangeListener`, `FormattersMatchData`, `ConstString`, maps/vectors, and LLDB shared pointers.

## Integration Points
Owned by `FormatManager`; used by `DataVisualization::Categories` and type formatter command implementations.

## Risks
Enabled-position ordering is user-visible. Deleting or disabling categories must notify revisions and avoid stale shared pointers in active lookups.

## Test/Build Signals
Tests should cover category creation, deletion, enable position insertion, disable by name/SP/language, iteration order, and formatter lookup across multiple categories.

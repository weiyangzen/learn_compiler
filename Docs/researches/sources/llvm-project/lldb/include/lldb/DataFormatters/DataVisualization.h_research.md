# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/DataVisualization.h

## Purpose
Provides the high-level static front end for LLDB data visualization: formats, summaries, synthetic children, named summaries, and formatter categories.

## Important APIs/Data Structures
`DataVisualization` exposes `ForceUpdate`, `GetCurrentRevision`, `ShouldPrintAsOneLiner`, and lookup methods for type formats, summaries, filters, and synthetics. Nested `NamedSummaryFormats` manages named summaries. Nested `Categories` manages category add/delete/clear/enable/disable, language enablement, iteration, and count/index access.

## Control Flow
Clients call static APIs, which delegate to the global `FormatManager`. Category state and formatter revisions drive cache invalidation and lookup ordering.

## Dependencies
Depends on `FormatManager`, `TypeCategoryMap`, `TypeCategory`, `ValueObject`, type-name specifiers, and LLDB formatter shared pointers.

## Integration Points
Command objects, SB APIs, and value printing code use this as the public internal entry point for data formatter operations.

## Risks
Global/static state must keep revisions synchronized. Category enable order affects which formatter wins.

## Test/Build Signals
Tests should cover category lifecycle, named summaries, revision changes, language enable/disable, and lookup consistency with `ValueObjectPrinter`.

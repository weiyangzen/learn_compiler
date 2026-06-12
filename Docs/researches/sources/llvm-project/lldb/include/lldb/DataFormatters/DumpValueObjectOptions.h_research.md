# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/DumpValueObjectOptions.h

## Purpose
Collects all policy knobs for printing a `ValueObject`, including depth, type/name/value visibility, dynamic/synthetic use, summaries, pointer-as-array behavior, and validators.

## Important APIs/Data Structures
`DumpValueObjectOptions` exposes fluent setters and getters. Nested `PointerDepth` tracks pointer-recursion depth. `PointerAsArraySettings` controls array-style pointer printing. Callback types include declaration-printing helpers and child-printing deciders.

## Control Flow
Command/API layers build options, often starting from defaults or a value object. `ValueObjectPrinter` reads options to decide formatting, child traversal, summary use, pointer handling, and caps.

## Dependencies
Uses `ValueObject`, `TypeSummaryImpl`, `ConstString`, LLDB dynamic-value and format enums, and functional callbacks.

## Integration Points
Central configuration object for expression/result printing, frame variable output, and SB value dumping.

## Risks
Interacting flags can suppress important output. Depth and cap settings must prevent runaway recursion while preserving expected display.

## Test/Build Signals
Tests should cover default options, raw display, dynamic/synthetic combinations, pointer depth, pointer-as-array, child decider callbacks, and hidden root name/type settings.

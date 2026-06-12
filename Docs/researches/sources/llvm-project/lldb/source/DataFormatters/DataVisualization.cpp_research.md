# Research: sources/llvm-project/lldb/source/DataFormatters/DataVisualization.cpp

## Purpose

`DataVisualization.cpp` provides the public static facade over LLDB's process-wide `FormatManager`. It exposes format, summary, synthetic, category, named-summary, revision, and one-line display operations without requiring callers to own a manager instance.

## Important APIs and Data Structures

- A function-local static `FormatManager` is returned by `GetFormatManager()`.
- `DataVisualization` forwards format, summary, synthetic, and match queries to the manager.
- `DataVisualization::Categories` wraps category get/add/delete/clear/enable/disable/iteration/count operations.
- `DataVisualization::NamedSummaryFormats` wraps the manager's named summary container.

## Control Flow

All top-level calls delegate to the singleton manager. Category operations either look up named categories in the manager's `TypeCategoryMap` or map language types to `LanguageCategory` objects. Enabling a named category first disables it if already enabled, then reenables it at the requested position. Deleting disables first, then removes. Named summary operations directly manipulate the named summary container.

## Dependencies

The file depends on `FormatManager`, `LanguageCategory`, `TypeCategoryImpl`, `TypeSummaryImpl`, `TypeFormatImpl`, `SyntheticChildren`, `ValueObject`, `ConstString`, and formatter match types.

## Integration Points

Commands, SB API wrappers, language plugins, and value-object display code call `DataVisualization` as the central entry point to formatter state. It controls global category state and named summaries used by user commands and built-in formatters.

## Risks

The singleton manager is global process state, so category and named-summary changes affect all debugger users in the process. Category helper functions often call `GetCategory()` with creation enabled, so read-looking operations can create categories. `Categories::Clear(category)` assumes the category exists and clears only summaries, not all item kinds.

## Test/Build Signals

Build signals include DataFormatters library compilation. Runtime signals include `type summary/format/synthetic` commands, category enable/disable ordering, language-category toggling, named summary add/delete/clear, revision changes via `ForceUpdate()`, and formatter lookup through value-object display.

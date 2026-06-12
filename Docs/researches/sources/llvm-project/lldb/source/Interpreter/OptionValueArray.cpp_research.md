# Research: sources/llvm-project/lldb/source/Interpreter/OptionValueArray.cpp

## Purpose
Implements array-valued settings and option values. It supports dumping, JSON serialization, command-string parsing into typed elements, indexed subvalue lookup, mutation operations, `Args` export, and deep-copy rebinding for contained values.

## Important APIs and Data Structures
- `m_type_mask` constrains allowed element types, converted to an `OptionValue::Type` for display and parsing.
- `m_values` stores `OptionValueSP` elements.
- `SetArgs` implements assign, append, replace, insert-before, insert-after, remove, clear, and invalid operation handling.
- `GetSubValue` supports `[index]` and nested subvalue paths.

## Control Flow
`SetValueFromString` tokenizes input with `Args` then delegates to `SetArgs`. Insert/replace expect an index followed by one or more values and create elements with `OptionValue::CreateValueFromCStringForTypeMask`. Assign clears first, then appends. Remove validates all indexes before deleting sorted indexes in reverse order. Dumping suppresses element type labels for simple scalar types and preserves them for complex containers.

## Dependencies
Depends on `OptionValueArray.h`, `OptionValue.h`, `Args`, and `Stream`. It relies on concrete option constructors through the base factory.

## Integration Points
Used by `OptionValueArgs`, property settings with `eTypeArray`, nested settings paths, JSON settings output, and property helpers that expose array content as `Args`.

## Risks
The negative-index calculation appears suspicious: `new_idx = array_count - idx` for negative `idx` makes `-1` larger than the array rather than selecting the last element. Complex element arrays must subclass because the base factory cannot create multi-type or nested elements. Removal validates indexes as unsigned sizes, so negative strings fail rather than acting like reverse indexes.

## Test/Build Signals
Tests should cover all mutation operations, out-of-range diagnostics, nested `[index].subvalue` lookup, JSON output, and deep-copy parent preservation. `settings set/append/replace/remove` array-style tests are the most direct runtime signals.

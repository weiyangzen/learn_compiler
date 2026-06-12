# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/FormattersContainer.h

## Purpose
Provides generic storage, matching, autocomplete, and change notification for registered type formatters.

## Important APIs/Data Structures
`IFormatChangeListener` reports changes and current revision. `TypeMatcher` supports exact, regex, and callback matching, strips `class`/`struct`/`enum`/`union` qualifiers, and recreates type-name specifiers. `FormattersContainer<ValueType>` stores ordered pairs of `TypeMatcher` and formatter shared pointer, with `Add`, `Delete`, `Get`, `GetExact`, index access, `ForEach`, `Clear`, `GetCount`, and `AutoComplete`.

## Control Flow
Adding a formatter stamps its revision, deletes an existing matcher created by the same string, appends the new entry, and notifies the listener. Lookup scans in reverse registration order, then validates candidate flags with `FormattersMatchCandidate::IsMatch`.

## Dependencies
Uses `FormatClasses`, `TypeFormat`, `TypeSummary`, `TypeSynthetic`, `RegularExpression`, `CompletionRequest`, `ValueObject`, mutexes, and shared pointers.

## Integration Points
`TypeCategoryImpl`, named summaries, and `FormatManager` use this as the underlying container for formatter entries.

## Risks
Reverse-order matching means latest registration wins. Callback matchers need script interpreter availability. Recursive mutex protects operations but does not give stable iterators outside callbacks.

## Test/Build Signals
Tests should cover exact/regex/callback matching, qualifier stripping, delete-by-original-match-string, autocomplete, reverse precedence, and revision notifications.

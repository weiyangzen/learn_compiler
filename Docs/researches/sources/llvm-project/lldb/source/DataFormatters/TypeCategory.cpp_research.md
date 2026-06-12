# Research: sources/llvm-project/lldb/source/DataFormatters/TypeCategory.cpp

## Purpose
`TypeCategory.cpp` implements `TypeCategoryImpl`, the per-category container for LLDB data formatter entries. A category owns four formatter tables: value formats, summaries, filters, and synthetic children. It also tracks enablement, language applicability, and display metadata used by formatter commands and lookup paths.

## Important APIs/Data Structures
- `TypeCategoryImpl` aggregates `m_format_cont`, `m_summary_cont`, `m_filter_cont`, and `m_synth_cont`, all backed by formatter containers declared in the data formatter headers.
- `IsApplicable(lldb::LanguageType)` checks category languages against a value object's runtime/display language. Empty language lists behave as `eLanguageTypeUnknown`, which matches all languages.
- `Get(...)` overloads retrieve `TypeFormatImplSP`, `TypeSummaryImplSP`, or `SyntheticChildrenSP` from candidate type matches.
- `FormatCategoryItems` bitmasks select which formatter families are affected by `Clear`, `Delete`, `GetCount`, `AnyMatches`, and `AutoComplete`.
- Accessors such as `GetFormatAtIndex`, `GetTypeNameSpecifierForSummaryAtIndex`, and `GetSyntheticForType` expose category contents to command/UI code.

## Control Flow
Construction initializes all four containers with the same `IFormatChangeListener` and starts disabled. Lookup first rejects disabled or language-inapplicable categories, then asks the relevant formatter container to match the `FormattersMatchVector`. Synthetic lookup is special: it probes both filter and scripted synthetic containers and returns the newer entry by comparing formatter revisions. Administrative operations fan out over the selected item bitmask. `Enable` updates state under a recursive mutex and notifies the change listener.

## Dependencies
This file depends mainly on `lldb/DataFormatters/TypeCategory.h` and `lldb/Target/Language.h`. It uses LLDB public enums and shared-pointer typedefs, `ConstString`, `StreamString`, recursive locking, and the formatter container interfaces supplied by the header.

## Integration Points
`TypeCategoryMap` orders and queries enabled `TypeCategoryImpl` instances. `FormatManager` and command implementations use the category accessors to add, remove, list, autocomplete, and match user-visible formatter entries. `ValueObject` formatter discovery eventually flows through these `Get` overloads when deciding how to print a value.

## Risks
Language matching is intentionally broad for C, C++, Objective-C, and Objective-C++; changes can affect which formatter wins for mixed-language targets. Synthetic lookup depends on revision ordering between filters and scripted synthetics, so stale revisions can silently choose the wrong provider. Enablement changes notify listeners while mutating shared formatter state, making lock ordering and listener side effects important.

## Test/Build Signals
This source is built through the LLDB data formatter library. Useful validation signals are LLDB formatter command tests covering category enable/disable order, language-specific categories, filter versus synthetic precedence, and autocomplete/listing behavior. Runtime logging is minimal here, so regressions generally surface through data formatter lookup results.

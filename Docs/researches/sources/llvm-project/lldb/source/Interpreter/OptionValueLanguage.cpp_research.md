# Research: sources/llvm-project/lldb/source/Interpreter/OptionValueLanguage.cpp

## Purpose
Implements programming-language option values. It displays and serializes language names, parses language strings, and handles clear/assign/replace for `lldb::LanguageType` settings.

## Important APIs and Data Structures
- `m_current_value` and `m_default_value` are `LanguageType` enum values.
- `Language::GetNameForLanguageType` prints and serializes names.
- `Language::GetLanguageTypeFromString` parses user input.

## Control Flow
Clear resets and notifies. Assign/replace parse a string to a language enum. A non-unknown result is stored, marked as set, and notified; unknown language strings become `Status` errors. Unsupported operations delegate to base errors.

## Dependencies
Uses `OptionValueLanguage.h`, `Language`, `OptionValue`, `Stream`, and `StringList`.

## Integration Points
Used by `Property` for language settings and by the base factory for language values in collections. It integrates LLDB settings with target language plugins and expression behavior.

## Risks
`eLanguageTypeUnknown` cannot be assigned by name through this parser because unknown parse results are treated as errors. Keep behavior aligned with `Language` registry changes.

## Test/Build Signals
Tests should cover known language strings, unknown diagnostics, clear/default display, JSON language names, and settings built from `eTypeLanguage` definitions.

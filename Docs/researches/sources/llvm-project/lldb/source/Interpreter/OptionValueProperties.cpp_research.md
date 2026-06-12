# Research: sources/llvm-project/lldb/source/Interpreter/OptionValueProperties.cpp

## Purpose
Implements hierarchical property collections for LLDB settings. It initializes properties from definitions, resolves nested setting paths, exposes typed property helpers, dumps/settings JSON output, clones global properties into local copies, and supports description/apropos queries.

## Important APIs and Data Structures
- `m_properties` stores `Property` objects; `m_name_to_index` maps property names to vector indexes.
- `Initialize` consumes `PropertyCollectionDefinition` and assigns parent links.
- `GetSubValue` and `SetSubValue` parse dotted, array, and dictionary paths.
- Typed getters expose path mappings, file lists, args, dictionaries, file specs, integers, and strings.
- `m_expected_path` and `VerifyPath` check TableGen parent/path consistency in debug builds.

## Control Flow
Initialization wraps each definition in a `Property`, records its index, sets the value parent, and saves the expected path. Subvalue lookup splits at `.`, `[`, or `{`, retrieves the top-level property, then delegates to child values. Experimental setting paths are allowed to be missing without errors. Dump and JSON iterate properties through `GetPropertyAtIndex`, respecting changed-only and transparent-value flags. Deep copy clones only non-global property values when making local settings.

## Dependencies
Uses `UserSettingsController`, all option value subclasses via `OptionValues.h`, `Property`, `Args`, `Flags`, `Stream`, and `StringList`.

## Integration Points
This file is the settings tree backbone for `settings set/show/list`, target/thread/debugger property scopes, property descriptions, apropos search, and local-vs-global property inheritance.

## Risks
Path parsing is string-grammar-sensitive and must stay aligned with array/dictionary subvalue parsers. Experimental settings intentionally suppress some errors, which can hide misspellings under `.experimental`. Deep copy preserves global property value sharing but clones non-global values; incorrect `IsGlobal` metadata can cause surprising sharing or isolation.

## Test/Build Signals
Tests should cover nested settings, experimental missing paths, local copy isolation, JSON output, changed-only dumps, apropos results, typed getter/setter helpers, and debug builds that exercise `VerifyPath` assertions.

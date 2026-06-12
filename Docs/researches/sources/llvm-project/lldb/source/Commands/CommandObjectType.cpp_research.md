# Research: sources/llvm-project/lldb/source/Commands/CommandObjectType.cpp

## Purpose
`CommandObjectType.cpp` implements LLDB's `type` command family. It lets users define, list, inspect, delete, and clear data formatters: formats, summaries, filters, synthetic children, and formatter categories. It also implements `type lookup` for language-aware type/declaration lookup.

## Important APIs/Data Structures
The formatter commands are organized around `CommandObjectTypeFormat`, `CommandObjectTypeSummary`, `CommandObjectTypeFilter`, `CommandObjectTypeSynth`, and `CommandObjectTypeCategory`, all loaded by `CommandObjectType`. Shared helper classes include `CommandObjectTypeFormatterDelete`, `CommandObjectTypeFormatterClear`, the `CommandObjectTypeFormatterList<FormatterType>` template, and `CommandObjectFormatterInfo<FormatterType>`.

Formatter payloads use `TypeFormatImpl`, `TypeSummaryImpl`, `StringSummaryFormat`, `ScriptSummaryFormat`, `TypeFilterImpl`, `SyntheticChildren`, and `ScriptedSyntheticChildren`. Registration and lookup go through `DataVisualization::Categories`, `DataVisualization::NamedSummaryFormats`, `TypeCategoryImpl`, `TypeMatcher`, `FormatterMatchType`, and `FormattersMatchCandidate`. Scripted formatters use `ScriptInterpreter` and multiline `IOHandlerDelegateMultiline` callbacks.

## Control Flow
`CommandObjectType` registers the `category`, `filter`, `format`, `summary`, `synthetic`, and `lookup` subcommands. `type format add` parses format/category/cascade options, creates either a normal format or enum-type format entry, validates regexes when requested, and adds entries to a category.

`type summary add` dispatches between string summaries and Python summaries. Python summaries may reference an existing function, wrap a one-line script, or prompt through an IO handler for multiline code. String summaries validate empty and recursive summary strings before registration. Named summaries are stored separately in `NamedSummaryFormats`.

`type synthetic add` accepts either a Python class name or multiline class definition. `type filter add` builds a `TypeFilterImpl` from child expression paths. Both check for same-category conflicts between filters and synthetic providers for exact type-name matches. Delete, clear, and list commands use shared base/template logic to operate by formatter kind across categories, languages, or all categories.

Category commands define, enable, disable, delete, and list categories, including language-backed categories and wildcard enable/disable. `type lookup` parses raw options separately from the type specifier, chooses a language or searches globally, prioritizes the selected frame's guessed language, and asks each language's `TypeScavenger` to find and dump results.

## Dependencies
The file depends on command parsing, IO handlers, `DataVisualization`, formatter classes, `Debugger`, `ScriptInterpreter`, `Language`, `Target`, `Thread`, `StackFrame`, `Symbol`, `ValueObject`, `RegularExpression`, `StringList`, and LLVM utilities. Generated option tables are included from `CommandOptions.inc` for each command group.

## Integration Points
Formatter registration directly affects value display in commands such as `frame variable` and expression result printing. `type ... info` evaluates expressions in the current frame and asks the resulting `ValueObject` which formatter applies. Category enablement controls formatter precedence through `DataVisualization::Categories`. Scripted formatter paths integrate with the debugger's Python interpreter when Python support is enabled. `type lookup` integrates with language plugins through `Language::GetTypeScavenger` and language-specific help.

## Risks
Formatter matching is subtle: exact, regex, callback recognizer, typedef cascade, pointer/reference skipping, and array shorthand conversion can all change which values are affected. The file includes safeguards for invalid regexes, recursive summaries, missing Python objects, and conflicts between filters and synthetic providers, but many checks are best-effort because commands can run before binaries are loaded. Multiline Python entry depends on IO handler baton ownership and Python availability. `type lookup` does a global search after a failed guessed-language search, which can be slow or produce language-dependent results.

## Test/Build Signals
Build signals include generated option table consistency, formatter class API drift, and Python-conditional compilation paths. Runtime tests should cover adding/listing/deleting/clearing every formatter kind, regex and callback recognizers, named summaries, array type shorthand, invalid regexes, filter/synthetic conflicts, category language enable/disable behavior, formatter info expression evaluation, Python-disabled errors, and `type lookup` with explicit language, guessed language, global fallback, and help output.

# Research: sources/llvm-project/lldb/include/lldb/Target/Language.h

## Purpose
`Language.h` defines LLDB's language plugin interface. It covers source-file recognition, formatters, type lookup, method-name parsing, demangling and display policies, truth/nil semantics, exception-breakpoint descriptions, supported-language queries, and language-specific breakpoint filtering.

## Important APIs/Data Structures
`LanguageProperties` exposes global language settings such as line-breakpoint filtering. `Language` derives from `PluginInterface` and includes nested type scavengers for language-aware type lookup: `TypeScavenger`, `ImageListTypeScavenger`, `EitherTypeScavenger`, and `UnionTypeScavenger`.

Other key structures are `FunctionNameRepresentation`, `MethodNameVariant`, and `MethodName`. Major virtual/static APIs include `FindPlugin`, `GetLanguageType`, `IsSourceFile`, formatter finders, `GetPossibleFormattersMatches`, `GetMethodName`, `GetFunctionNameInfo`, `SymbolNameFitsToLanguage`, `DemangledNameContainsPath`, `IsLogicalTrue`, `IsNilReference`, `GetFunctionDisplayName`, language-name conversion helpers, language-family predicates, alternate mangling generation, `FilterForLineBreakpoints`, and exception keyword/support queries.

## Control Flow
Plugin lookup selects a language by enum, file path, or both. Formatter and type lookup methods dispatch to language plugins. `MethodName` lazily parses full names when basename/context/arguments are requested. Type scavengers search execution-context image lists and either stop at the first match (`Either`) or union results from all scavengers (`Union`).

## Dependencies
The header depends on formatter classes, highlighters, `PluginInterface`, type systems, string printers, LLDB public/private declarations, and standard functional/memory/set/vector headers.

## Integration Points
Language plugins affect expression evaluation, source breakpoint filtering, variable formatting, function display, symbol lookup, exception breakpoint UI, type lookup, REPL/type-system support, and frame comparison.

## Risks
Language matching should avoid overclaiming symbols or files. Lazy method parsing must preserve string lifetimes through `ConstString`/`StringRef` usage. Formatter matching crosses language boundaries, so prefix/suffix and nil handling must not assume one runtime. Incorrect line-breakpoint filtering can drop valid breakpoint locations.

## Test/Build Signals
Tests should cover plugin lookup by language/file, method-name parsing, demangled path matching, formatter candidate generation, nil/logical truth behavior, language-family predicates, exception keyword text, and line-breakpoint filtering.

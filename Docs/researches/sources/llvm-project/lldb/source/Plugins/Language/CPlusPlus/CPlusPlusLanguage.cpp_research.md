# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/CPlusPlusLanguage.cpp

## Purpose
This file implements LLDB's C++ language plugin. It handles plugin registration, C++ method-name parsing, demangled-name slicing, symbol language recognition, alternate mangling generation, data formatter registration for major C++ standard libraries, hardcoded summaries/synthetics, source-file detection, C++ function display formatting, frame-format variables, and C++ language plugin settings.

## Important APIs and Data Structures
Core plugin APIs include `Initialize`, `Terminate`, `CreateInstance`, `GetMethodName`, `GetFunctionNameInfo`, `SymbolNameFitsToLanguage`, `GetDemangledFunctionNameWithoutArguments`, `GetTypeScavenger`, `GetFormatters`, `GetHardcodedSummaries`, `GetHardcodedSynthetics`, `IsNilReference`, `IsSourceFile`, `GetFunctionDisplayName`, `HandleFrameFormatVariable`, and `DebuggerInitialize`.

The nested `CxxMethodName` parsing path uses `TrySimplifiedParse`, `Parse`, `GetBasenameNoTemplateParameters`, and `ContainsPath`. Demangled-name helpers consume `DemangledNameInfo` ranges for basename, template arguments, return types, qualifiers, scope, suffix, and argument list. Alternate mangling support uses `TypeSubstitutor` and `CtorDtorSubstitutor`, both built on `llvm::itanium_demangle::AbstractManglingParser`.

Formatter registration is grouped into `LoadLibCxxFormatters`, `LoadLibStdcppFormatters`, `LoadCommonStlFormatters`, `LoadMsvcStlFormatters`, and `LoadSystemFormatters`. The file registers summaries and synthetic children for strings, string views, containers, smart pointers, optionals, variants, atomics, chrono types, ordering types, coroutine handles, block pointers, function pointers, and vector types.

## Control flow
At initialization, the plugin registers itself as `cplusplus`. For method names, it first attempts a fast simplified parse for common forms, then falls back to `CPlusPlusNameParser`. `GetFunctionNameInfo` classifies full, method, and basename lookup behavior, removing basename lookup when trailing qualifiers make it unsafe.

Formatter setup is lazy and one-time through `llvm::call_once` in `GetFormatters`, loading libc++ first, then libstdc++, MSVC-specific formatters, common dispatching formatters, and system character formatters. Hardcoded summary and synthetic finders are also initialized once. Frame-format variables use `DemangledNameInfo` from `Mangled` names where possible and fall back to printing demangled arguments for symbol-only frames.

Alternate mangling generation applies common Itanium substitutions for const methods, static linkage, char signedness, long width, unsigned long width, and constructor/destructor aliases. `FindBestAlternateFunctionMangledName` asks the symbol file for mangled names matching a scope-qualified name and chooses the best argument/qualifier match.

## Dependencies
The file depends on LLVM string utilities and Itanium demangler internals, LLDB plugin manager, mangled name handling, demangled name metadata, modules, symbol files, variables, data formatter APIs, format entities, target/language interfaces, logging, and value objects. It also depends on many local formatter headers: `BlockPointer.h`, `CPlusPlusNameParser.h`, `Coroutines.h`, `CxxStringTypes.h`, `Generic.h`, `LibCxx.h`, `LibCxxAtomic.h`, `LibCxxVariant.h`, `LibStdcpp.h`, `MSVCUndecoratedNameParser.h`, and `MsvcStl.h`.

## Integration points
The plugin integrates with LLDB's language plugin registry, breakpoint/function lookup, frame display formatting, data visualization categories, C++ runtime and Clang type system dependencies, symbol files for alternate manglings, and debugger settings through generated `LanguageCPlusPlusProperties.inc` files. It is the registration hub for formatter implementations in the C++ plugin target.

## Risks
The file contains many regex-based formatter matches, so ordering and regex specificity are important; comments note libstdc++ formatters load after libc++ because later matches have priority. Method parsing uses both heuristic and token-based paths, so malformed demangled names may fall back or be rejected differently. Alternate Itanium mangling substitution uses internal demangler parser hooks and intentionally returns an empty `ConstString` when no substitution occurs. Frame-format variable handling depends on valid `DemangledNameInfo` ranges and logs errors when missing. Formatter dispatchers must distinguish MSVC STL from libstdc++ by layout, which can be brittle across library versions.

## Test/Build Signals
Build signals include successful compilation with all formatter dependencies and generated language property includes. Test signals should cover C++ symbol recognition, method-name parsing and `ContainsPath`, demangled range extraction, alternate mangling generation, function display and frame-format variables, source-file suffix detection, nil reference summary, formatter registration order, and formatter behavior across libc++, libstdc++, MSVC STL, block pointers, coroutine handles, and vector types.

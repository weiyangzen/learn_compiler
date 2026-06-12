# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/CPlusPlusLanguage.h

## Purpose
This header declares LLDB's C++ language plugin class and its public language-specific services. It exposes method-name parsing, function-name classification, demangled-name component extraction, alternate mangling generation, formatter access, source-file recognition, frame-format support, and plugin lifecycle hooks.

## Important APIs and Data Structures
`CPlusPlusLanguage` derives from `Language`. Its nested `CxxMethodName` derives from `Language::MethodName` and adds `ContainsPath`, `GetBasenameNoTemplateParameters`, `Parse`, and `TrySimplifiedParse`. Public plugin methods include `GetMethodName`, `GetFunctionNameInfo`, `GetLanguageType`, `GetUserEntryPointName`, `GetTypeScavenger`, `GetFormatters`, `GetHardcodedSummaries`, `GetHardcodedSynthetics`, `IsNilReference`, `GetNilReferenceSummaryString`, `IsSourceFile`, `Initialize`, `Terminate`, `CreateInstance`, `GetPluginNameStatic`, `SymbolNameFitsToLanguage`, `DemangledNameContainsPath`, `GetDemangledFunctionNameWithoutArguments`, `GetFunctionDisplayName`, `HandleFrameFormatVariable`, `ExtractContextAndIdentifier`, `GenerateAlternateFunctionManglings`, `FindBestAlternateFunctionMangledName`, Itanium substitution helpers, `GetInstanceName`, and `GetFunctionNameFormat`.

Static demangled slicing helpers operate on `llvm::StringRef` plus `DemangledNameInfo`, returning basename, template arguments, left/right return type pieces, qualifiers, scope, function arguments, and suffix.

## Control flow
The header defines the C++ plugin's interface to LLDB's generic `Language` framework. LLDB creates an instance through `CreateInstance` for C++ language types, then calls virtual methods to format names, identify symbols, discover types, provide formatters, and render frame-format variables.

## Dependencies
The header includes `<set>`, `<vector>`, LLVM `StringRef`, `lldb/Target/Language.h`, `lldb/Utility/ConstString.h`, and LLDB private declarations. It references `Mangled`, `SymbolContext`, `ExecutionContext`, `FormatEntity`, `DemangledNameInfo`, `CompilerType`, `ValueObject`, and formatter-related types through LLDB declarations.

## Integration points
The class is the central integration point between LLDB's language abstraction and C++-specific behavior. It connects symbol lookup, demangling, type scavenging, data visualization, frame rendering, debugger settings, and C++ expression/runtime conventions such as `this` and `main`.

## Risks
The API surface is broad and tightly coupled to demangler metadata and formatter behavior. Comments contain minor spelling issues, but the functional risk is that callers must pass valid `DemangledNameInfo` ranges to static slicing helpers. Itanium substitution helpers explicitly support only Itanium ABI manglings; MSVC behavior is handled elsewhere.

## Test/Build Signals
Build validation is successful implementation of the `Language` virtual interface. Tests should cover language instance creation, every demangled slicing helper, function-name info classification, source-file detection, alternate mangling helpers, formatter retrieval, hardcoded formatter finders, and frame-format variable rendering.

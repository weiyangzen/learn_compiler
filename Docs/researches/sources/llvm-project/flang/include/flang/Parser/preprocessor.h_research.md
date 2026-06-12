# Research: sources/llvm-project/flang/include/flang/Parser/preprocessor.h

## Purpose

This header declares the Fortran-aware preprocessing layer used by prescanning. It implements macro definitions, macro replacement, conditional directives, line directives, and macro listing without requiring a separate preprocessing-only mode for ordinary source files.

## Important APIs/data structures

- `Definition` represents object-like, function-like, variadic, disabled, and predefined macro definitions.
- `Definition::Apply` expands a macro with argument token sequences, with special handling for preprocessing `#if` expressions.
- `Preprocessor` owns macro names, definitions, conditional-stack state, and the `AllSources` reference used to preserve provenance for expansions.
- Public operations include `DefineStandardMacros`, `Define`, `Undefine`, `IsNameDefined`, `IsNameDefinedEmpty`, `IsFunctionLikeDefinition`, `MacroReplacement`, `Directive`, and `PrintMacros`.
- `MacroReplacement` supports partial function-like macro handling through an optional index return path, allowing recursive replacement to stop cleanly at incomplete macro calls.

## Control flow

During prescanning, preprocessing tokens are collected into `TokenSequence` objects. Directives are routed through `Directive`, which may mutate definitions, conditional state, line mappings, or prescanner position. Ordinary token sequences pass through `MacroReplacement`, which delegates to `ReplaceMacros` and `Definition::Apply` as macro names are found. Disabled macro markers prevent recursive self-expansion.

## Dependencies

The header depends on `char-block.h`, `provenance.h`, `token-sequence.h`, LLVM `raw_ostream`, and standard containers. It is tightly coupled to `Prescanner`, `TokenSequence`, and `AllSources`.

## Integration points

- `Parsing` owns a `Preprocessor`.
- The prescanner calls directive and replacement APIs while building `CookedSource`.
- `AllSources::AddMacroCall` is the provenance integration point for expansion text.
- Macro printing supports frontend options that emit preprocessor definitions.

## Risks

- Macro replacement must preserve token boundaries and provenance; mistakes can break diagnostics and source mapping.
- Conditional state is stack-based, so skipped conditional branches and nested directives are a common source of edge cases.
- Partial function-like macro behavior is subtle and shared with other Fortran preprocessors, so changes can alter compatibility.
- `definitions_` keys are `CharBlock`s whose backing storage is managed by saved names; lifetime management is critical.

## Test/build signals

Regression tests should cover object-like, function-like, variadic, predefined, empty, and recursive macros; disabled self-reference; `#if` expressions; nested conditionals; `#line`; macro dumps; provenance after expansion; and incomplete function-like macro invocations.

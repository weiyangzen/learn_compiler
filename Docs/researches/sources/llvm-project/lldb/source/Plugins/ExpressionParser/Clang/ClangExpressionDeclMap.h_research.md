# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionDeclMap.h

## Purpose

`ClangExpressionDeclMap.h` declares the expression declaration map that extends `ClangASTSource` with LLDB expression semantics: tracking external entities found during parsing, building the materialized argument struct, resolving function addresses, and managing persistent variables.

## Important APIs and Data Structures

- `ClangExpressionDeclMap` derives from `ClangASTSource`.
- Parse lifecycle methods are `WillParse`, `InstallCodeGenerator`, `InstallDiagnosticManager`, and `DidParse`.
- `AddPersistentVariable`, `AddValueToStruct`, `DoStructLayout`, `GetStructInfo`, `GetStructElement`, `GetFunctionInfo`, and `GetSymbolAddress` are consumed by IR transformation and execution prep.
- `TargetInfo` records byte order and address byte size.
- `ParserVars` holds execution context, symbol context, persistent variables, target info, materializer, code generator, and diagnostics for one parse.
- `StructVars` holds materialized struct size, alignment, layout status, and result variable name across materializations.
- Private helpers declare lookup paths for persistent decls, context class types, local-variable namespace, modules, locals, functions, globals, registers, generic symbols, and types.

## Control flow

The owning expression helper creates the map before parsing. `WillParse` activates `ParserVars` and binds the map to the current execution context and optional materializer. As Clang asks for names, the override of `FindExternalVisibleDecls` resolves expression entities and delegates shared type lookup to the base class. During IR rewriting, `IRForTarget` calls the struct and function APIs to convert parser declarations into runtime addresses and materialized fields. `DidParse` releases parser-only state after parsing.

## Dependencies

The header depends on `ClangASTSource`, `ClangExpressionVariable`, `Materializer`, LLDB `Value`, `ExecutionContext`, `SymbolContext`, `TaggedASTType`, Clang declarations, and LLVM dense maps. It uses `ClangPersistentVariables`, `TypeSystemClang`, `VariableSP`, `ValueObjectSP`, `Function`, `Symbol`, `RegisterInfo`, and module/namespace abstractions through forward declarations and method signatures.

## Integration points

`ClangExpressionHelper::DeclMap` exposes this object to `ClangExpressionParser`. `IRForTarget` uses the public IR-facing APIs to rewrite variable references and function calls. `Materializer` receives the entities that must exist in the runtime argument struct. `ClangPersistentVariables` stores and retrieves `$` variables and persistent declarations. `NameSearchContext` is used to synthesize Clang declarations in the parser AST.

## Risks

The class has two lifetimes: persistent object lifetime and parse-scoped `ParserVars`; methods that assert `m_parser_vars` must only run while parsing or IR transformation is active. The materialized struct state is invalidated when new fields are added. `GetParserID` uses the object address as a key into variable-side parser/JIT state, so object lifetime and cleanup matter. Subclassing `GetPersistentDecl` can affect lookup precedence. Context-object and qualifier flags alter C++ member-call legality and must match source-wrapper generation.

## Test/Build Signals

Build signals include successful compilation against `ClangASTSource`, `Materializer`, and expression-variable APIs. Runtime signals include correct external lookup ordering, persistent variable definition/redefinition handling, variable materialization, register access, function resolution, and parser cleanup. Focused tests should cover parse without a frame, parse with only a target/process, object-context evaluation, and repeated expressions using the same persistent-variable store.

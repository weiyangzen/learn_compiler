# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionDeclMap.cpp

## Purpose

`ClangExpressionDeclMap.cpp` implements expression-specific external declaration lookup and materialization bookkeeping. It maps Clang parser declarations back to LLDB variables, registers, symbols, persistent variables, functions, and context types so generated IR can be rewritten and run against the target.

## Important APIs and Data Structures

- `WillParse`, `DidParse`, `InstallCodeGenerator`, and `InstallDiagnosticManager` manage parser-scoped state in `ParserVars`.
- `AddPersistentVariable`, `AddValueToStruct`, `DoStructLayout`, `GetStructInfo`, `GetStructElement`, and `GetFunctionInfo` form the `IRForTarget` contract.
- `FindExternalVisibleDecls` overrides `ClangASTSource` lookup to add expression entities before delegating to type/module/runtime lookup.
- Lookup helpers include `SearchPersistenDecls`, `LookUpLldbClass`, `LookUpLldbObjCClass`, `LookupLocalVarNamespace`, `LookupLocalVariable`, `LookupFunction`, `LookupInModulesDeclVendor`, `FindGlobalVariable`, and `GetSymbolAddress`.
- Declaration creation helpers include `AddExpressionVariable`, `AddOneVariable`, `AddOneGenericVariable`, `AddOneRegister`, `AddOneFunction`, `AddContextClassType`, and `AddOneType`.
- `m_found_entities` stores looked-up entities; `m_struct_members` stores entities that must be materialized into the argument struct.

## Control flow

Before parsing, `WillParse` captures the execution context, frame symbol context, target persistent-variable state, scratch AST availability, target byte order/address size, and optional materializer. During Clang lookup, the map first handles namespace contexts, root translation-unit lookup, and the special `$__lldb_local_vars` namespace. Root lookup gives precedence to persistent declarations, handles special `$__lldb_class` and `$__lldb_objc_class` type names, resolves persistent variables and registers for `$` names, then tries locals, globals, functions, module declarations, and generic data symbols.

Local variable lookup uses the frame block's compiler declaration context, forces variable declarations to be parsed, matches declarations back to `Variable` objects, and creates `ValueObjectVariable` wrappers. For lambdas, it also treats captures found through `ClangExpressionUtil::GetLambdaValueObject` as local variables. Function lookup searches debug-info functions and symbols, prunes shadowed overloads by declaration depth when possible, imports concrete function declarations or module functions, and falls back to generic function declarations for symbols.

When IR rewriting asks for materialization, `AddValueToStruct` finds the previously looked-up entity, records its LLVM value, enables JIT vars, and asks `Materializer` to add a persistent variable, symbol, register, variable, or value object. `DoStructLayout` then reads final byte size and alignment from the materializer, and `GetStructElement` exposes per-field declaration, LLVM value, offset, and name to `IRForTarget`.

After parsing, `DidParse` disables parser-specific variable state on found entities and target persistent variables so stale parser pointers do not survive.

## Dependencies

This implementation depends on `ClangASTSource`, `ClangExpressionVariable`, `ClangPersistentVariables`, `ClangModulesDeclVendor`, `NameSearchContext`, `ClangExpressionUtil`, `Materializer`, `ExecutionContext`, `StackFrame`, `RegisterContext`, LLDB symbol/type/variable APIs, Objective-C runtime support, and `TypeSystemClang`.

## Integration points

`ClangExpressionParser` installs the map as the parser external source and passes the AST consumer and diagnostic manager. `IRForTarget` uses the map to discover target addresses, materialized struct layout, and function pointers. `Materializer` owns the runtime storage layout. Persistent expression state provides `$` variables and hand-loaded module declarations. The base `ClangASTSource` remains responsible for type, namespace, module type, and Objective-C fallback lookup.

## Risks

Parser state is intentionally temporary; failing to call `DidParse` can leave `ClangExpressionVariable` parser vars pointing at dead AST nodes. The lookup order is user-visible, especially persistent declarations shadowing locals and symbols. Register and generic-symbol lookup relies on `$` naming and target register contexts. Function pruning depends on imported Clang types and declaration depth, so incomplete debug info can produce ambiguous or generic declarations. Materializer offsets are treated as authoritative; mismatches between `AddValueToStruct`, `DoStructLayout`, and `GetStructElement` can corrupt expression arguments. Context-class synthesis must preserve CV qualifiers unless explicitly ignored.

## Test/Build Signals

Build signals include compatibility with LLDB `Materializer`, `ExpressionVariable`, symbol, and Clang AST APIs. Runtime signals include expressions reading/writing locals, globals, registers, persistent variables, lambda captures, C++ `this`, Objective-C `self`, overloaded functions, module functions, and data symbols. Tests should cover result persistent-variable creation, duplicate persistent variable diagnostics, struct materialization offsets, no-process static interpretation paths, and cleanup after parse failures.

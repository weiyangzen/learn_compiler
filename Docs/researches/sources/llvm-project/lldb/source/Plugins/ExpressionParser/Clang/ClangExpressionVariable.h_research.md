# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionVariable.h

## Purpose

`ClangExpressionVariable.h` declares the Clang-backed expression variable abstraction used for LLDB expression locals, persistent variables, and JIT materialized values. It adds Clang declaration and LLVM IR bookkeeping on top of the generic `ExpressionVariable` API.

## Important APIs and Data Structures

- `ClangExpressionVariable` extends `ExpressionVariable` with LLVM RTTI.
- `ParserVars` stores per-parser `clang::NamedDecl`, LLVM value, LLDB `Value`, source `VariableSP`, symbol pointer, and value-object provider callback.
- `JITVars` stores per-parser alignment, size, and struct offset for materialization.
- `EnableParserVars`, `DisableParserVars`, `GetParserVars`, `EnableJITVars`, `DisableJITVars`, and `GetJITVars` manage parser-id keyed state.
- `FindVariableInList(...)` finds a Clang expression variable by `NamedDecl` and parser id.
- `PointValueAtData(...)` and `GetTypeFromUser()` expose data/type integration.

## Control flow

Callers create variables, enable parser state for the active parse, attach Clang/LLVM/LLDB metadata, and later enable JIT state when struct layout is known. Lookup walks an `ExpressionVariableList`, dynamically casts entries, and compares stored `NamedDecl` pointers for the current parser id.

## Dependencies

The header depends on LLDB `Value`, `ExpressionVariable`, `TaggedASTType`, `ConstString`, `ValueObject`, Clang `NamedDecl`, and LLVM RTTI/casting support.

## Integration points

`ClangExpressionDeclMap`, persistent expression state, materializers, and `IRForTarget` use this type to connect Clang declarations to target-memory slots and LLVM globals. The parser-id maps allow multiple expression parses to annotate the same persistent variable without permanently keeping transient AST/IR pointers.

## Risks

Parser/JIT state is keyed by integer parser ids; stale ids or missing `Disable*Vars` calls can leave obsolete mappings. `FindVariableInList` compares raw `NamedDecl` pointers, so it only works within compatible AST/import lifetimes. The deleted copy operations avoid duplicating ownership-sensitive frozen data and metadata maps.

## Test/Build Signals

Useful signals are successful expression parsing across local variables and persistent variables, correct materializer struct offsets, no use-after-free of parser metadata after parse cleanup, and RTTI casts working through generic expression variable lists.

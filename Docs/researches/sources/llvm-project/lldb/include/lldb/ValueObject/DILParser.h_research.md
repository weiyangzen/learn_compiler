# Research: sources/llvm-project/lldb/include/lldb/ValueObject/DILParser.h

## Purpose
Declares the recursive-descent parser for DIL's C++-like expression grammar and the diagnostic error type used for parse failures.

## Important APIs/Data Structures
`ErrorCode` classifies parse outcomes. `DILDiagnosticError` carries rendered diagnostic details and supports cloning. `DILParser::Parse` is the public entry point and returns `llvm::Expected<ASTNodeUP>`.

## Control Flow
The parser consumes a `DILLexer`, runs precedence-ordered parse routines from expression down through additive, multiplicative, unary, postfix, primary, literals, casts, type IDs, and type specifiers. Tentative parse failures roll back lexer position and consume provisional errors.

## Dependencies
Depends on diagnostics rendering, execution context scope, `Status`, `DILAST`, `DILLexer`, LLVM `Error`, `StackFrame`, and `CompilerType`.

## Integration Points
Sits between lexer and evaluator, producing AST nodes with context-sensitive type resolution from the stack frame.

## Risks
Recursive descent and tentative parsing are prone to incorrect rollback or stale error propagation. Parser context lifetime is external. Type parsing must stay aligned with the supported DIL grammar and mode.

## Test/Build Signals
Tests should cover grammar precedence, nested names, casts, builtin types, pointer declarators, invalid syntax diagnostics, and rollback cases.

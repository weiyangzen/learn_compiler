# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ASTResultSynthesizer.h

## Purpose
`ASTResultSynthesizer.h` declares the `ASTResultSynthesizer` Clang `SemaConsumer`, which inserts LLDB expression result variables into ASTs and records persistent declarations when parsing succeeds.

## Important APIs and Data Structures
The public API includes construction with a passthrough consumer, `Initialize()`, `HandleTopLevelDecl()`, passthrough AST-consumer methods, `InitializeSema()`, `ForgetSema()`, and `CommitPersistentDecls()`. Private helpers cover top-level transformation, Objective-C/function result synthesis, body rewriting, and persistent type/decl recording. Data members track `ASTContext`, passthrough consumers, collected `NamedDecl *`, `Target &`, active `Sema *`, and top-level mode.

## Control flow
The declared design is a pass-through consumer chain: it observes declarations, mutates target expression bodies, forwards events to downstream consumers, and later commits recorded persistent declarations if parsing completed successfully.

## Dependencies
The header depends on LLDB `Target` and Clang `SemaConsumer`, with forward declarations for Clang AST node types.

## Integration points
The Clang expression parser constructs this consumer around code generation or other AST consumers. It integrates with persistent expression state through `CommitPersistentDecls()`.

## Risks
The class stores raw pointers to Clang context, Sema, and passthrough consumers; lifetime must be managed by the parser pipeline. Forgetting to call `CommitPersistentDecls()` after success would lose persistent declarations, while committing after failure would register invalid AST state.

## Test/build signals
Build signals include override compatibility with Clang's `SemaConsumer`. Runtime signals include correct `$__lldb_expr_result` synthesis and persistent declaration visibility across expression evaluations.

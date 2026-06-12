# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseConstraintsCheck.cpp

## Purpose
Implements `modernize-use-constraints`, converting `enable_if` patterns in function templates to C++20 `requires` clauses.

## Important APIs/Data Structures
Uses `FunctionTemplateDecl`, `FunctionDecl`, `TypeLoc`, `TemplateSpecializationTypeLoc`, `TemplateParameterList`, and `EnableIfData`. Helpers match `enable_if::type` and `enable_if_t`, extract condition/type text, find insertion points, and produce fix-it vectors.

## Control Flow
The matcher targets single-declaration function template definitions and binds the return type. `check` first tries `enable_if` in the return type, then trailing unnamed template parameter forms. It extracts the condition and return/default type source text, rejects existing associated constraints, finds the insertion point before a body, deleted marker, or constructor initializer colon, and emits removal/replacement plus `requires condition`.

## Dependencies
Depends on AST templates, AST matchers, lexer utilities, and `<optional>/<utility>`.

## Integration Points
Registered as `modernize-use-constraints` and language-gated to C++20.

## Risks
The transformation is syntax-sensitive and limited to specific `enable_if` shapes. Existing constraints are not merged. Constructors, deleted functions, comments, and double-slash tokens require careful insertion and trimming logic.

## Test/Build Signals
Tests should cover return-type and trailing-template-parameter forms, `enable_if` vs `enable_if_t`, one/two arguments, constructors, deleted functions, existing requires clauses, multiple redeclarations, comments, and unsupported shapes.

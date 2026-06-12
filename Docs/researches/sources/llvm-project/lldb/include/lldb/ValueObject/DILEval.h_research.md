# Research: sources/llvm-project/lldb/include/lldb/ValueObject/DILEval.h

## Purpose
Declares the DIL interpreter that evaluates AST nodes into LLDB `ValueObject` results.

## Important APIs/Data Structures
Free functions `LookupIdentifier` and `LookupGlobalIdentifier` resolve names. `Interpreter` implements `Visitor`, stores target, expression text, scope value, stack-frame scope, dynamic/synthetic policy, member-access checking, and global lookup policy. It declares helpers for integer promotion, arithmetic conversion, pointer offsets, scalar ops, member access, casts, array subscripting, dereference, and bit extraction.

## Control Flow
Clients construct an `Interpreter`, call `Evaluate(ASTNode)`, and evaluation recursively visits nodes. Helper methods resolve identifiers, convert operands, apply operators, and construct resulting `ValueObjectSP` instances or LLVM errors.

## Dependencies
Depends on `DILAST.h`, `DILParser.h`, LLVM `StringRef` and `Error`, `ValueObject`, `CompilerType`, `Target`, and `StackFrame`.

## Integration Points
Connects DIL syntax to LLDB's expression/value model, type system, target context, and frame-local variable lookup.

## Risks
C/C++ arithmetic conversion and pointer arithmetic rules are subtle. Dynamic/synthetic settings affect lookup and member access behavior. Error locations depend on stable source offsets from the AST.

## Test/Build Signals
Tests should cover locals/globals, dynamic values, synthetic values, all arithmetic operators, pointer arithmetic, array access, casts, bit extraction, and diagnostic quality.

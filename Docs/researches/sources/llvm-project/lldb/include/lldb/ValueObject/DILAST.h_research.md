# Research: sources/llvm-project/lldb/include/lldb/ValueObject/DILAST.h

## Purpose
Defines the abstract syntax tree for LLDB's Data Inspection Language expressions and the visitor interface used by the evaluator.

## Important APIs/Data Structures
Core enums are `NodeKind`, `UnaryOpKind`, `BinaryOpKind`, `CastKind`, and `IntegerTypeSuffix`. `ASTNode` is the base class with `Accept`, location, and kind. Derived nodes represent identifiers, member access, unary/binary operations, array subscripts, bit extraction, integer/float/bool literals, casts, and errors. `Visitor` declares one `Visit` method per node kind.

## Control Flow
The parser creates an `ASTNodeUP` tree. Evaluation calls `Accept`, which dispatches to `Visitor::Visit` for the concrete node type and returns `llvm::Expected<lldb::ValueObjectSP>`.

## Dependencies
Depends on `DILLexer.h`, `ValueObject.h`, LLVM `Error`, APInt/APFloat through included headers, and LLDB `CompilerType`.

## Integration Points
This is the common AST contract between `DILParser` and `DILEval`, and it returns normal LLDB `ValueObject` results.

## Risks
Adding a node kind requires updates in parser, evaluator, `Visitor`, and classof helpers. Node ownership is unique-pointer based; getters return references and assume child nodes exist.

## Test/Build Signals
Tests should parse and evaluate each node kind, operator, literal suffix, cast kind, and error node. Build failures are expected if `Visitor` implementations are not updated for new nodes.

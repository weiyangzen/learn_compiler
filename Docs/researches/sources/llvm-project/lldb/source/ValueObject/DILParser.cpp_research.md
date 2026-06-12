# Research: sources/llvm-project/lldb/source/ValueObject/DILParser.cpp

## Purpose

`DILParser.cpp` implements the recursive-descent parser and diagnostic rendering for LLDB's Data Inspection Language. It converts a `DILLexer` token stream into DIL AST nodes that can be evaluated by `DILEval.cpp`, including arithmetic, casts, unary operators, member access, array subscripts, bitfield extraction, literals, identifiers, and a limited type-id grammar.

## Important APIs/Data Structures

- `DILDiagnosticError` carries source location, severity, message, and rendered caret diagnostics for user expressions.
- `DILParser::Parse` is the entry point. It constructs a parser, runs it, and returns an `ASTNodeUP` or an error.
- Expression parsing is split by precedence: `ParseExpression`, `ParseAdditiveExpression`, `ParseMultiplicativeExpression`, `ParseCastExpression`, `ParseUnaryExpression`, `ParsePostfixExpression`, and `ParsePrimaryExpression`.
- Type parsing uses `ParseTypeId`, `ParseBuiltinType`, `ParseTypeSpecifierSeq`, `ParseTypeSpecifier`, `ParseTypeName`, and `ResolveTypeDeclarators`.
- Identifier parsing uses `ParseIdExpression`, `ParseNestedNameSpecifier`, and `ParseUnqualifiedId`.
- Literal parsing uses `ParseIntegerLiteral`, `ParseFloatingPointLiteral`, and `ParseBooleanLiteral`.
- `BailOut`, `Expect`, and `ExpectOneOf` centralize error setting and recovery-by-jumping-to-EOF.

## Control Flow

`Parse` creates a parser with the input expression, lexer, stack frame, dynamic-value mode, and DIL mode. `Run` parses an expression and then expects EOF. Additive and multiplicative parsers build left-associative `BinaryOpNode`s. Multiplication is blocked outside full mode even though `*` can be unary dereference in simpler modes.

`ParseCastExpression` tentatively treats `(` as the start of a type-id, saves the lexer index, and rolls back if a type-id is not found. Successful type-id parsing builds a `CastNode`; otherwise parsing falls back to unary/primary expression handling. Postfix parsing wraps a base expression in array, bitfield range, member, and arrow nodes. Primary parsing recognizes numeric literals, booleans, identifiers, and parenthesized expressions.

Type parsing first tries built-in type names through target scratch type systems. If that fails, it builds a qualified type name, resolves it from target images, and rejects ambiguous cases where an identifier or global variable with the same spelling should win over a type name.

## Dependencies

The parser depends on `DILLexer.h`, `DILAST.h`, and `DILEval.h` for token streams, AST node classes, and identifier lookup used during type-vs-identifier disambiguation. It uses `CompileUnit`, `ExecutionContextScope`, `LanguageRuntime`, `StackFrame`, target `ModuleList`, `TypeQuery`, and `CompilerType` to resolve user-defined and built-in types. LLVM support includes `StringRef`, `formatv`, `APInt`, `APFloat`, and error utilities.

## Integration Points

Parser AST nodes are consumed directly by `Interpreter` in `DILEval.cpp`. The parser shares source locations with lexer tokens so evaluator diagnostics can point back to the original expression. It also calls `LookupIdentifier` and `LookupGlobalIdentifier` from the evaluator layer to prefer variables over same-named types during cast parsing. `DILDiagnosticError` is used by both lexer and evaluator to produce consistent user-facing diagnostics.

## Risks

Tentative parsing of casts is sensitive to lexer rollback and type lookup. Any type grammar expansion can change whether `(name)` is parsed as a parenthesized expression or cast. `ParseBuiltinType` contains a `continue` when it sees `const` or `volatile` without advancing the lexer in that branch, which is a potential infinite loop if qualifiers are present in cast type syntax. User-defined type lookup is exact and target-image based, so aliases, elaborated type specifiers, and incomplete type names may not parse as users expect. The parser supports anonymous namespace spelling specially, which is useful but brittle because it recognizes a textual debug-info spelling rather than a normal C++ grammar form.

## Test/Build Signals

Within the listed files, build sensitivity comes from the parser's dependency on lexer token APIs, DIL AST constructors, evaluator lookup helpers, and `CompilerType` type resolution APIs. Useful behavioral signals are correct AST construction for precedence, postfix chains, casts versus parenthesized expressions, qualified identifiers, literals, anonymous namespaces, and caret-rendered `DILDiagnosticError` output for bad tokens or missing delimiters.

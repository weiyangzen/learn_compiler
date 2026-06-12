# Research: sources/linux/rust/syn/stmt.rs

## Purpose
This file defines block and statement AST nodes and implements parsing/printing for local bindings, items, expression statements, and statement-position macros.

## Important APIs/data structures
- `Block` stores a brace token and `Vec<Stmt>`.
- `Stmt` is `Local`, `Item`, `Expr(Expr, Option<Token![;]>)`, or `Macro(StmtMacro)`.
- `Local` stores attributes, `let`, pattern, optional initializer, and semicolon.
- `LocalInit` stores `=`, expression, and optional `else` diverging expression.
- `StmtMacro` stores attributes, `Macro`, and optional semicolon.

## Control flow
`Block::parse_within` consumes empty semicolons, then repeatedly calls `parse_stmt`, enforcing semicolon requirements between statements. `parse_stmt` parses outer attributes, uses lookahead to distinguish brace macros, locals, items, and expressions, and delegates item parsing when item-like tokens are present. `stmt_local` handles optional type ascription and `let else`. `stmt_expr` reparents attributes onto the leftmost expression target and converts macro expressions with semicolon or brace delimiters into `Stmt::Macro`.

## Dependencies
It depends on attributes, classification helpers, expressions, items, macros, patterns, paths, tokens, and types.

## Integration points
Blocks are used by function bodies, const pattern parsing, parse_quote special cases, and expression nodes elsewhere. Statement printing delegates to expression printing and fixup context.

## Risks
Statement/item/expression ambiguity is high for macros, `const`, `async`, `static`, `unsafe`, and contextual `union`. Semicolon enforcement depends on expression classification.

## Test/build signals
Doc examples cover block parsing. Important regressions include empty statements, `let else`, brace macro statements, expression statements requiring semicolons, and outer attribute placement.

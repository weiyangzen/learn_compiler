# Research: sources/linux/rust/syn/fixup.rs

## Purpose

This file implements print-time expression fixups that preserve parse behavior when an expression AST is converted back to tokens. It decides when parentheses are needed beyond ordinary precedence, especially for statement boundaries, match arms, conditions, jumps, ranges, casts, and generics-adjacent operators.

## Important APIs and Data Structures

- `FixupContext` stores the current printing context: previous and next operator precedence, statement and match-arm modes, condition mode, leftmost/rightmost subexpression state, optional operand state, and whether the next operator can begin generics.
- `FixupContext::NONE` is the minimal default context.
- Constructors `new_stmt`, `new_match_arm`, and `new_condition` create context roots for specific grammar positions.
- `leftmost_subexpression_with_operator`, `leftmost_subexpression_with_dot`, `rightmost_subexpression`, and `rightmost_subexpression_fixup` derive child contexts.
- `parenthesize` and `precedence` determine whether a given expression needs grouping or adjusted effective precedence.
- The internal `Scan` enum and `scan_left`/`scan_right` analyze whether an expression would be consumed, fail, or bail out in surrounding grammar.

## Control Flow

Expression printers in `expr.rs` pass a `FixupContext` down to subexpressions. Left-subexpression helpers set the next-operator context and statement or match-arm boundary flags. Right-subexpression helpers set previous-operator context and preserve condition-specific restrictions. `parenthesize` checks non-precedence grammar hazards such as braced expressions at statement head, struct literals in conditions, valueless jumps, and optional operands.

When simple precedence is not enough, `leftmost_subexpression_precedence` and `rightmost_subexpression_precedence` call `scan_right` and `scan_left`. `scan_right` recursively walks expression shapes such as assignment, binary, prefix, range, break, return, yield, closure, and let to determine whether printing without parentheses would change how following tokens attach.

## Dependencies

The file depends on `classify`, `Expr`, `Precedence`, and, under `full`, specific expression structs such as `ExprBreak`, `ExprRange`, `ExprReturn`, `ExprYield`, `ExprClosure`, and prefix expression forms. It also depends on `ReturnType` for closure body handling.

## Integration Points

`expr.rs` printing uses this module for almost every expression with subexpressions. Classification helpers determine whether expressions require semicolons as statements, commas as match arms, or have leading labels/trailing paths. The module is print-only infrastructure but is grounded in parser behavior, so it bridges the parser and quote output.

## Risks

The logic encodes Rust grammar edge cases that are easy to regress with seemingly local changes. Many fields exist only under `full`, so reduced feature builds exercise a smaller path. Incorrect fixups can emit syntactically valid tokens that parse into a different AST, which is worse than a compile error for transformation tools. Casts before generic-looking operators are especially sensitive because `<` can begin generic arguments.

## Test and Build Signals

Strong signals are parse-print-parse equivalence tests for expressions in statement, condition, and match-arm positions; operator adjacency tests around assignment, ranges, comparisons, prefixes, jumps, closures, lets, casts, and method/field/call trailers; and feature-matrix builds. Regression tests should include examples where extra parentheses are required to avoid early statement termination.

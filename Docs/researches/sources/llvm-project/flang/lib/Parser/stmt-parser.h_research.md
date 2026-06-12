# Research: sources/llvm-project/flang/lib/Parser/stmt-parser.h

## Purpose

`stmt-parser.h` defines reusable parser combinators for Fortran statements. It wraps production parsers with label recognition, source tracking, end-of-statement handling, directive boundaries, and recovery behavior used across grammar implementation files.

## Important APIs and Data Structures

- `label` parses Fortran numeric statement labels.
- `unterminatedStatement(p)` constructs `Statement<P>` with optional labels but without consuming the terminator.
- `statement(p)`, `unlabeledStatement(p)`, and `unambiguousStatement(p)` are statement wrappers for common contexts.
- End markers include `atEndOfStmt`, `endOfLine`, `semicolons`, `endOfStmt`, `forceEndOfStmt`, and `skipToNextLineIfAny`.
- Recovery helpers include `inStmtErrorRecovery`, `skipStmtErrorRecovery`, `executionPartErrorRecovery`, and END-statement-specific recovery parsers.
- Directive helpers include `beginDirective` and `endDirective`.

## Control Flow

Grammar files pass a production parser into `statement()` or a variant. The wrapper first skips statement-leading trivia, optionally parses a label, captures source with `sourced`, constructs the parse-tree statement node, then consumes or recovers at the statement terminator. Recovery parsers skip within or across lines while avoiding likely construct terminators such as `END`, `CONTAINS`, `ELSE`, `CASE`, and directive end markers.

## Dependencies

The header depends on `basic-parsers.h` and `token-parsers.h`, including token primitives, source tracking, parser combinators, and language-feature checks for empty statements.

## Integration Points

Nearly every statement parser in the Flang grammar uses these wrappers. `program-parsers.cpp` uses them for program units, declarations, and end statements, while executable and directive parser files use the same recovery primitives to keep parse-tree construction synchronized after errors.

## Risks

End-of-statement and recovery behavior is global parser infrastructure. Overly aggressive skipping can swallow construct terminators; overly conservative recovery can cascade diagnostics. The distinction between `statement()` and `unambiguousStatement()` matters because the latter force-recovers trailing garbage only when a production cannot be a prefix of another valid statement.

## Test and Build Signals

Signals include parsing labels, semicolon-separated statements, empty statements under extension controls, malformed statements with local recovery, construct end recovery, directive line boundaries, and no regressions in diagnostic cascades for bad execution-part input.

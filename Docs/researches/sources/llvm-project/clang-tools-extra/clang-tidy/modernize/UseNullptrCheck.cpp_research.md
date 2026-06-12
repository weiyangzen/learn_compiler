# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseNullptrCheck.cpp

## Purpose
Implements `modernize-use-nullptr`, replacing null pointer constants and configured null macros with `nullptr` where safe.

## Important APIs/Data Structures
Uses `CastExpr`, `ImplicitCastExpr`, `CXXRewrittenBinaryOperator`, `RecursiveASTVisitor`, `SourceManager`, and option lists `NullMacros`/`IgnoredTypes`. `MacroArgUsageVisitor` validates macro argument uses, and `CastSequenceVisitor` performs replacement discovery.

## Control Flow
Matchers bind implicit null-to-pointer/member-pointer casts and outer explicit cast sequences, with special handling for rewritten binary operators. `check` verifies rewritten-operator operand consistency and runs `CastSequenceVisitor`. The visitor identifies the first replaceable subexpression in cast sequences, handles macro argument and macro body expansions, validates all macro argument uses produce null-pointer casts, skips ignored destination types, and replaces same-file ranges with `nullptr`.

## Dependencies
Depends on modernize matcher utilities, option parsing, AST context, recursive AST visitors, AST matchers, and lexer macro/source APIs.

## Integration Points
Registered as `modernize-use-nullptr`. Options are `NullMacros` and `IgnoredTypes`. Enabled for C++11 and C23.

## Risks
Macro handling is the main complexity: replacing a macro argument is safe only if every use has null-pointer semantics. Explicit cast sequences and rewritten operators can create ambiguous or duplicated replacements if ancestor checks fail.

## Test/Build Signals
Tests should cover `0`, `NULL`, `__null`, explicit casts, member pointers, macro bodies, macro arguments with mixed uses, ignored comparison-category types, rewritten comparisons, templates, and C23 mode.

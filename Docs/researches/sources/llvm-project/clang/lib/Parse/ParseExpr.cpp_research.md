# Research: sources/llvm-project/clang/lib/Parse/ParseExpr.cpp

Source group: `group-004952-837e80aacf18`
Grouped report: `Docs/researches/groups/group-004952-837e80aacf18_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseExpr.cpp`

Core expression parser for Clang. This file turns token streams into expression ASTs across C, C++, Objective-C, OpenCL, CUDA, SYCL, OpenMP/OpenACC, GNU/MS extensions, and newer C++ features. The main pattern is: parse a leaf or unary form with `ParseCastExpression`, then assemble precedence-sensitive operators with `ParseRHSOfBinaryExpression`, and finally build postfix chains with `ParsePostfixExpressionSuffix`.

Important symbols and flow:
- `ParseExpression`, `ParseAssignmentExpression`, `ParseConditionalExpression`, `ParseConstantExpression*`, `ParseCaseExpression`, `ParseConstraint*Expression` are entry points for different grammar/evaluation contexts.
- `ParseRHSOfBinaryExpression` is the precedence climber. It handles associativity, ternary `?:`, fold-expression early exits, Objective-C++ token reinterpretation, brace-init RHS recovery, and recovery AST creation via `Actions.CreateRecoveryExpr`.
- `ParseCastExpression` is the large dispatcher for primary/unary/cast syntax. It distinguishes parenthesized expressions vs casts vs compound literals vs statement expressions, recognizes language-specific constructs (`co_await`, `requires`, `typeid`, `__builtin_*`, lambdas, blocks, Objective-C message syntax), and delegates semantic construction to `Actions.*`.
- `ParseParenExpression` is the key ambiguity resolver for `(`-started forms, including C++ ambiguous type-id parsing, Objective-C ARC bridge casts, OpenCL vector literals, OpenMP array shaping, fold expressions, and GNU statement expressions.
- `ParsePostfixExpressionSuffix` handles subscripts, calls, member access, postfix `++/--`, CUDA exec config `<<<...>>>`, OpenMP/OpenACC array sections, C++23 multi-dimensional subscripts, and member-completion-sensitive recovery.
- Helper/feature-specific parsers include `ParseBuiltinPrimaryExpression`, `ParseUnaryExprOrTypeTraitExpression`, `ParseGenericSelectionExpression`, `ParseFoldExpression`, `ParseAvailabilityCheckExpr`, `ParseBlockLiteralExpression`, `ParseSYCLUniqueStableNameExpression`, and `ParseBuiltinPtrauthTypeDiscriminator`.

Dependencies and configuration:
- Heavy reliance on `Parser` state (`Tok`, `PP`, `PreferredType`, `GreaterThanIsOperator`, `InMessageExpression`, `OpenMPDirectiveParsing`, `AllowOpenACCArraySections`, etc.) and RAII helpers such as `EnterExpressionEvaluationContext`, `BalancedDelimiterTracker`, `ColonProtectionRAIIObject`, `ExtensionRAIIObject`, `InMessageExpressionRAIIObject`, `TentativeParsingAction`.
- Semantic integration is centralized through `Actions`/`Sema`: AST node creation (`ActOnBinOp`, `ActOnCallExpr`, `ActOnCastExpr`, `ActOnConditionalOp`, `ActOnStringLiteral`, etc.), code completion, typo correction, OpenMP/OpenACC/CUDA/SYCL/ObjC hooks, and recovery nodes.
- Token/feature gating depends on `getLangOpts()`: many branches are enabled only for C++11/17/23, ObjC, Reflection, Blocks, OpenCL, OpenMP 5.0+, C23/C2y, ARC, CUDA, SYCL.

Integration role:
- This is the parser-side hub for expression syntax, bridging lexer tokens to sema actions before AST finalization. It is also a major error-recovery layer: it emits diagnostics, reinjects/unconsumes tokens, preserves partial LHS expressions, and fabricates recovery expressions so later parsing can continue.
- It participates directly in editor tooling: many code-completion entry points are embedded in normal parsing paths, often with preferred-type propagation.

Risks and tricky areas:
- Ambiguity density is very high: `(` can start casts, parenthesized expressions, compound literals, statement expressions, fold expressions, OpenMP shaping, or vector literals. Small changes can easily regress disambiguation.
- Recovery paths are subtle: token reinjection (`PP.EnterToken`, `UnconsumeToken`) and special cases around commas, `>>`, `caretcaret`, and Objective-C++ alternate operator tokens affect surrounding grammar, not just the local node.
- Language-mode combinatorics are large. Examples: ObjC++ lambda vs message-send, C++23 multidimensional subscripts vs OpenMP/OpenACC sections, transform-type-trait fallback to identifiers, ARC bridge casts, OpenCL function-pointer rejection after postfix parsing.
- `ParseRHSOfBinaryExpression` and `ParseParenExpression` are central risk surfaces for precedence/associativity and diagnostic quality; they also carry many extension-specific exceptions.

Study notes:
- Read in this order: `ParseExpression` -> `ParseAssignmentExpression` -> `ParseCastExpression` -> `ParsePostfixExpressionSuffix` -> `ParseRHSOfBinaryExpression` -> `ParseParenExpression`.
- Track where syntax parsing ends and semantic construction begins: nearly every successful parse path terminates in an `Actions.*` call.
- The file is a good map of Clang’s extension surface area; searching on `getLangOpts()` conditions shows how expression grammar is specialized per language mode.
- Recovery behavior matters as much as successful parsing here; many branches exist primarily to produce better diagnostics or preserve AST shape after errors.

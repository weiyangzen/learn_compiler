# Research: sources/llvm-project/clang/lib/Format/TokenAnnotator.cpp

Source group: `group-004912-e98c9cbe3099`
Grouped report: `Docs/researches/groups/group-004912-e98c9cbe3099_research.md`

## `sources/llvm-project/clang/lib/Format/TokenAnnotator.cpp`

Purpose: this is clang-format’s semantic annotation pass over a tokenized `AnnotatedLine`. It upgrades raw `FormatToken`s into richer token types, matches scopes/parens/angles/braces, infers declaration vs expression context, inserts fake parentheses for precedence grouping, and computes spacing, breaking, penalties, and line classification used by later formatting stages.

Important symbols/configuration:
- `mustBreakAfterAttributes`, `isCppAttribute`, `isCSharpAttributeSpecifier`, `isLambdaParameterList`, `isKeywordWithCondition`: local heuristics for language-specific syntax recognition.
- `AnnotatingParser`: main single-line parser. Key methods:
  - `parseLine()` classifies line type (`LT_*`) and walks tokens.
  - `consumeToken()` is the central dispatcher for token-type refinement and recursive parsing of scopes.
  - `parseParens`, `parseSquare`, `parseBrace`, `parseAngle` resolve matching delimiters and infer roles like function decl parens, ObjC selectors, array subscripts, template openers/closers, dict literals, Verilog/TableGen constructs.
  - `determineTokenType`, `modifyContext`, `determineStarAmpUsage`, `rParenEndsCast`, `isStartOfName` implement most C++/ObjC/JS/C#/Java/Proto/Verilog/TableGen heuristics.
  - `Context` and `ScopedContextCreator` carry parser state: current delimiter kind, expression/declaration mode, ObjC selector tracking, special modes like constructor initializer, template argument, C11 `_Generic`, Qt property, Verilog instance ports, TableGen DAG args.
- `ExpressionParser`: second pass that adds `FakeLParens/FakeRParens` by operator precedence, letting formatter treat binary/unary expressions as grouped trees without a full AST.
- `TokenAnnotator::annotate()`: orchestrates parser + expression parser, recurses into child lines, applies ctor/dtor name refinement, sets line-level defaults.
- `calculateFormattingInformation()`: computes `SpacesRequiredBefore`, `CanBreakBefore`, `MustBreakBefore`, `SplitPenalty`, `TotalLength`, array-of-struct alignment metadata, and indentation levels.
- Style-driven behavior is pervasive. Notable knobs used here include:
  - break/spacing: `BreakAfterAttributes`, `BreakAfterReturnType`, `BreakBeforeReturnType`, `BreakBeforeBinaryOperators`, `BreakConstructorInitializers`, `BreakInheritanceList`, `BreakTemplateDeclarations`, `BreakBeforeCloseBracket*`, `BreakBeforeInlineASMColon`
  - packing/alignment: `PackParameters`, `PackArguments`, `PackConstructorInitializers`, `PointerAlignment`, `ReferenceAlignment`, `AlignAfterOpenBracket`, `AlignArrayOfStructures`
  - spaces: `SpaceBeforeParens*`, `SpacesInParens*`, `SpacesInSquareBrackets`, `SpacesInAngles`, `SpacesInContainerLiterals`, `SpaceBeforeCpp11BracedList`, `SpaceAfterCStyleCast`, `SpaceAroundPointerQualifiers`
  - language-specific toggles: ObjC, JS/TS, C#, Java, Verilog, Proto, TableGen options.

Dependencies:
- Internal formatter types: `TokenAnnotator.h`, `FormatToken.h`, `AnnotatedLine`, `FormatStyle`, `AdditionalKeywords`, `CommaSeparatedList`, token/block/line enums like `TT_*`, `BK_*`, `LT_*`, `ScopeType`.
- Clang lexer/token APIs: `clang/Basic/TokenKinds.h`, `LangOptions`, token precedence helpers.
- LLVM utilities: `SmallPtrSet`, `SmallVector`, debug logging via `llvm/Support/Debug.h`.

Integration role:
- This file sits between lexical tokenization/unwrapped-line parsing and the final line-breaking/whitespace decision logic.
- It is effectively the formatter’s syntax inference engine for cases where no AST is available.
- Downstream formatting quality depends heavily on these annotations: whether a token is a binary operator vs pointer/reference, a cast vs function type, a dict literal vs block, a template closer vs `>` operator, etc.

Risks:
- Heuristic density is very high; many branches are language- and style-sensitive, so regressions are easy when adding new syntax.
- `parseAngle()` explicitly notes complexity and uses `NonTemplateLess` to avoid exponential behavior; template-vs-operator disambiguation remains fragile.
- Incorrect declaration/expression inference (`IsExpression`, `CanBeExpression`, `FirstStartOfName`) can cascade into wrong pointer/reference spacing, wrong function-decl detection, and poor wrapping.
- The file mixes several language frontends in one parser; local fixes for JS/C#/Verilog/TableGen/Proto can unintentionally perturb C++ behavior.
- Deep nesting is handled by bailing out (`maxNestingDepth > 50` => `LT_Invalid`), favoring robustness over formatting quality.
- Many comments mark hacks/FIXMEs; especially around ObjC selectors, overloaded operators, casts, and TableGen handling.

Study notes:
- Read in this order: `annotate()` -> `AnnotatingParser::parseLine()` -> `consumeToken()` -> delimiter parsers (`parseParens/square/brace/angle`) -> `determineTokenType()` -> `ExpressionParser::parse()` -> `calculateFormattingInformation()`.
- The core mental model is “context stack + token relabeling + fake precedence parens,” not full parsing.
- For debugging behavior changes, watch token fields mutated here: `Type`, `MatchingParen`, `BlockKind`, `ParameterCount`, `FakeLParens/FakeRParens`, `MustBreakBefore`, `CanBreakBefore`, `SplitPenalty`.
- C++ correctness hotspots: `determineStarAmpUsage`, `rParenEndsCast`, function-declaration detection (`getFunctionName`, `isFunctionDeclarationName`), return-type break logic, template parsing in `parseAngle`.
- Non-C++ syntax support is substantial, not incidental: this file is a cross-language formatter decision table with recursive parsing scaffolding.

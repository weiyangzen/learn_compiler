# Research: sources/llvm-project/clang/unittests/AST/StructuralEquivalenceTest.cpp

Source group: `group-006107-593f2d849787`
Grouped report: `Docs/researches/groups/group-006107-593f2d849787_research.md`

## `sources/llvm-project/clang/unittests/AST/StructuralEquivalenceTest.cpp`
Purpose: exhaustive unit coverage for `clang::StructuralEquivalenceContext` across declarations, statements, templates, records, enums, Objective-C categories, lambdas, and cache behavior. The file is effectively a behavioral spec for what Clang currently treats as structurally equivalent across separately-built ASTs.

Important symbols/configuration:
- `StructuralEquivalenceTest` fixture owns two `ASTUnit`s plus source buffers, with helpers:
  - `makeASTUnits()` builds paired ASTs via `tooling::buildASTFromCodeWithArgs`.
  - `makeDecls()`, `makeNamedDecls()`, `makeTuDecls()` select nodes using AST matchers plus `FirstDeclMatcher`/`LastDeclMatcher`.
  - `StmtWithASTContext` pairs `Stmt*` with its `ASTContext*` for statement equivalence.
  - `testStructuralMatch()` constructs forward and reverse `StructuralEquivalenceContext`s and asserts symmetry.
- Configuration knobs exercised explicitly:
  - `StructuralEquivalenceKind::Default`
  - `StrictTypeSpelling=false`
  - `Complain=false`
  - `ErrorOnTagTypeMismatch=false`
  - optional `IgnoreTemplateParmDepth`
- `StructuralEquivalenceCacheTest` inspects `NonEquivalentDeclSet` caching, including cache keys sensitive to `IgnoreTemplateParmDepth`.

Dependencies:
- Core AST APIs: `ASTContext`, `Decl`, `DeclTemplate`, `ASTStructuralEquivalence`.
- Test AST synthesis: `ASTUnit`, `tooling::buildASTFromCodeWithArgs`, `getCommandLineArgsForTesting`.
- Matcher infrastructure: `clang::ast_matchers`, local `DeclMatcher.h`.
- Host/target dependency: some calling-convention tests gate on `llvm::sys::getDefaultTargetTriple()` and `x86_64`.

Integration role:
- Confirms equivalence semantics that AST import/merge logic relies on.
- Covers many language modes: C89/C99/C++03/C++11/C++17/C++20/ObjC/ObjC++.
- Several disabled/FIXME tests document known gaps: char signedness target dependence, namespace order sensitivity, unimplemented checks (`final`, inheritance access, some method/class cases), incorrect label matching.

Risks:
- Heavy dependence on matcher “first match” behavior means test intent can become brittle if AST shape changes.
- Disabled tests show semantics are incomplete or target-dependent.
- Some tests mutate AST internals (`removeDecl`, `addDeclInternal`, `startDefinition`), so they validate importer-like edge cases but also depend on internal invariants.

Study notes:
- Good entry point for understanding what Clang compares structurally: function exception specs, cv/ref qualifiers, friend ordering, anonymous/unnamed records, namespace context, template parameter depth, dependent template args, unresolved lookup, and operator-expression normalization.
- The statement section also shows where equivalence is value-based vs spelling-based: integer/floating literal spelling may differ while values match, but some enum constant expression spellings intentionally do not match.

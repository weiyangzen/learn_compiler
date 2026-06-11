# Research: sources/llvm-project/clang/unittests/Tooling/Syntax/BuildTreeTest.cpp

Source group: `group-006131-f20586dca297`
Grouped report: `Docs/researches/groups/group-006131-f20586dca297_research.md`

## `sources/llvm-project/clang/unittests/Tooling/Syntax/BuildTreeTest.cpp`
- Purpose: exhaustive parameterized tests for `clang::syntax::buildSyntaxTree`, asserting the dumped concrete syntax tree shape for declarations, statements, expressions, templates, macros, literals, and declarator edge cases.
- Important symbols: `BuildSyntaxTreeTest : SyntaxTreeTest`, `treeDumpEqual()`, `treeDumpEqualOnAnnotations()`, and `errorOK()`. `treeDumpEqualOnAnnotations()` uses `llvm::Annotations` plus `nodeByRange()` to validate subtrees for annotated source spans.
- Dependencies: relies on `TreeTestBase.h` for compiler setup, token manager/ar​​ena ownership, `buildTree()`, and subtree lookup; uses GoogleTest parameterization over `allTestClangConfigs()`.
- Integration role: this is the main behavioral spec for the syntax-tree builder across language modes and targets, including Windows delayed-template-parsing behavior gates like `hasDelayedTemplateParsing()`.
- Risks/limitations visible here: many tests explicitly document unsupported or lossy modeling via `UnknownExpression`, `UnknownStatement`, `UnknownDeclaration`, and `FIXME` notes; tree shape is string-dump based, so refactors in dump formatting or node-role naming can cause broad churn.
- Study notes: the file is effectively a feature matrix for syntax-tree coverage. The fastest way to learn supported syntax nodes is to scan the `TEST_P` names and note where version guards (`isCXX11OrLater()`, `isC99OrLater()`, etc.) and macro mutability markers (`unmodifiable`) appear.

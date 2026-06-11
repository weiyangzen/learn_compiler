# Research: sources/llvm-project/clang/unittests/ASTMatchers/Dynamic/ParserTest.cpp

Source group: `group-006111-cf8e8d12bd4b`
Grouped report: `Docs/researches/groups/group-006111-cf8e8d12bd4b_research.md`

## `sources/llvm-project/clang/unittests/ASTMatchers/Dynamic/ParserTest.cpp`
- Purpose: exercises the dynamic AST matcher parser end to end, from token parsing (`bool`, numbers, strings) through matcher construction, chaining (`.bind`, `.with`), multiline/comment handling, diagnostics, and completion.
- Important symbols: `MockSema` fakes `Parser::Sema` hooks, records matcher invocations in `Matchers`, stores `VariantValue` results and full diagnostic strings, and uses `expectMatcher()` to manufacture distinguishable matcher IDs. Helpers `matchesRange`, `getSingleMatcher`, `ParseWithError`, and `ParseMatcherWithError` keep assertions focused on parser behavior.
- Dependencies: `clang/ASTMatchers/Dynamic/Parser.h`, `Registry.h`, matcher test helpers from `ASTMatchersTest.h`, and gtest. Uses real matcher parsing in `Parser::parseMatcherExpression` plus `VariantMatcher`/`DynTypedMatcher`.
- Integration role: validates parser contracts expected by clang-query style dynamic matcher input, including named values, overload resolution, builder matchers (`mapAnyOf`), completion items, and precise line/column diagnostics.
- Risks: tests hard-code exact diagnostic text and completion formatting, so harmless wording or pretty-printing changes will break them; `lookupMatcherCtor` uses `find()` without safety checks, so malformed test setup would dereference `end()`.
- Study notes: useful entry point for understanding dynamic matcher UX. Follow `Parser::parseExpression`, `Parser::parseMatcherExpression`, and registry builder handling next.

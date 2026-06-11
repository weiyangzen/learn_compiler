# Research: sources/llvm-project/clang/unittests/Tooling/TestVisitor.h

Source group: `group-006131-f20586dca297`
Grouped report: `Docs/researches/groups/group-006131-f20586dca297_research.md`

## `sources/llvm-project/clang/unittests/Tooling/TestVisitor.h`
- Purpose: reusable utility layer for RecursiveASTVisitor-style tooling tests outside the syntax-tree subsystem.
- Important symbols: `detail::TestVisitorHelper`, its `Language` enum and `runOver()`, nested `FindConsumer` and `TestAction`, `detail::ExpectedLocationVisitorHelper`, public `TestVisitor`, and `ExpectedLocationVisitor`.
- Dependencies: uses `DynamicRecursiveASTVisitor`, `tooling::runToolOnCodeWithArgs()`, frontend action/consumer plumbing, and GoogleTest expectations.
- Integration role: provides a small harness for tests that want to run visitor logic over in-memory code snippets and optionally assert expected/disallowed source locations.
- Risks/limitations visible here: language coverage is hard-coded and slightly dated (`Lang_CXX2a` naming); `ExpectedLocationVisitorHelper` performs checks in its destructor, so failures are deferred and stateful; comments note CRTP alternatives for more advanced traversal modes.
- Study notes: this header is infrastructure, not a test itself. It is useful when reading other unit tests that inherit `TestVisitor` or `ExpectedLocationVisitor`.

# Research: sources/llvm-project/clang/unittests/Tooling/FixItTest.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/FixItTest.cpp`
Purpose: tests `fixit::getText`, `createRemoval`, and `createReplacement` across normal and macro-expanded code. Key symbols: `onlyCall` matcher helper plus repeated `FixItHint` assertions on ranges and inserted text. Deps: `FixIt.h`, AST matchers, `TestAST`, gtest. Role: locks down how fix-it utilities choose source text and spelling/expansion locations for nodes and macro arguments. Risks/study notes: many assertions depend on exact `printToString` location formatting and synthetic `input.mm` coordinates; error paths and multi-file behavior are not covered.

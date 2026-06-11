# Research: sources/llvm-project/clang/include/clang/Parse/CMakeLists.txt

Source group: `group-004807-2c1428859d87`
Grouped report: `Docs/researches/groups/group-004807-2c1428859d87_research.md`

## `sources/llvm-project/clang/include/clang/Parse/CMakeLists.txt`

Purpose: declares TableGen-generated parser support headers for Clang parse-time attribute handling. This is build configuration, not runtime logic.

Important configuration:
- `clang_tablegen(AttrParserStringSwitches.inc -gen-clang-attr-parser-string-switches ...)`
- `clang_tablegen(AttrSubMatchRulesParserStringSwitches.inc -gen-clang-attr-subject-match-rules-parser-string-switches ...)`
- Both derive from `../Basic/Attr.td` and add `-I ${CMAKE_CURRENT_SOURCE_DIR}/../../`, so parse-layer generated code depends on shared attribute definitions in Clang Basic.

Dependencies:
- CMake `clang_tablegen` macro.
- `Attr.td` as the schema/source of truth for attribute metadata.
- Generated `.inc` files are intended for inclusion by parser implementation code elsewhere.

Integration role:
- Keeps parser keyword/string-switch logic synchronized with attribute definitions.
- Separates declarative attribute metadata from generated parser dispatch code.

Risks:
- Build fragility if `Attr.td` changes incompatibly with expected generator backends.
- Include path assumptions are relative and easy to break during directory reorganization.
- Generated headers are not visible here, so consumers must match their emitted APIs exactly.

Study notes:
- Follow `Attr.td` and the corresponding `-gen-clang-*` backends to understand what parser-side lookup structures are emitted.
- This file is a narrow bridge between declarative attribute metadata and parser compilation artifacts.

# Research: sources/llvm-project/clang/tools/clang-import-test/CMakeLists.txt

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-import-test/CMakeLists.txt`
Purpose: build recipe for `clang-import-test`, a testbed around AST importing/merging. Important symbols/config: links AST/basic/codegen/driver/frontend/lex/parse/serialization plus LLVM `Core`, `Support`, `TargetParser`; depends on `intrinsics_gen`. Dependencies/integration: target is intentionally broad because it constructs parser, AST, importer, and IR-generation pieces in one executable. Risks/study notes: this is a test utility, not a slim production driver.

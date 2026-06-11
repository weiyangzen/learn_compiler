# Research: sources/llvm-project/clang/unittests/Tooling/StandardLibraryTest.cpp

Source group: `group-006130-ce1a87466666`
Grouped report: `Docs/researches/groups/group-006130-ce1a87466666_research.md`

## `sources/llvm-project/clang/unittests/Tooling/StandardLibraryTest.cpp`
- Purpose: tests the standard-library inclusion/symbol database and recognizer in `clang::tooling::stdlib`.
- Important symbols/configuration: `lookup()` resolves `NamedDecl`s from `TestAST`; tests cover `stdlib::Header::named/all`, `stdlib::Symbol::named/all/header/headers`, `stdlib::Recognizer`, language-specific behavior (`Lang::C` vs `Lang::CXX`), experimental namespaces, C compatibility mappings, and special C mappings like `size_t`.
- Dependencies: `clang/Tooling/Inclusions/StandardLibrary.h`, `clang/Testing/TestAST.h`, AST declaration/name APIs, LLVM casting/printing, gmock/gtest.
- Integration role: guards the static metadata used for header suggestion/inclusion analysis and verifies recognizer logic against inline namespaces, nested standard-library entities, and C/C++ namespace differences.
- Risks: recognizer behavior depends on curated stdlib metadata and namespace heuristics; incomplete mappings would surface as false negatives, while overbroad matching could misclassify user symbols.
- Study notes: the `Recognizer` tests are the most informative part because they show how real AST declarations are mapped back to canonical stdlib symbols despite inline namespaces and nesting.

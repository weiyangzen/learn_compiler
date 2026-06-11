# Research: sources/llvm-project/clang/test/Index/extract-api-cursor-cpp.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/extract-api-cursor-cpp.cpp`
Purpose: SGF single-symbol extraction test for a type alias, a class field, and a nested forward-declared struct. Study note: it validates generated symbol metadata such as `parentContexts`, `declarationFragments`, precise identifiers, and `pathComponents`, so it is more API-extraction oriented than classic indexing.

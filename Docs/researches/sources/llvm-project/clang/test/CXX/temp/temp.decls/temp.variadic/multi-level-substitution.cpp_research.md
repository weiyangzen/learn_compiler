# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/multi-level-substitution.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/multi-level-substitution.cpp`
Purpose: stresses substitution when packs are matched across multiple template nesting levels, including type packs, non-type packs, function types, and template-template packs. Key symbols are the many `Inner` partial specializations in `PacksAtDifferentLevels`, plus regression cases `PR13811`, `ExpandingNonTypeTemplateParameters`, `ExpandingFunctionParameters`, `PR10230`, and `PR13386`; this integrates deeply with substitution and pack-length checking, and risks are mostly intentional failures proving the compiler rejects mismatched pack arities and bad constant expressions.

# Research: sources/llvm-project/clang/include/clang/AST/QualTypeNames.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/QualTypeNames.h`
Declares utilities in `clang::TypeName` for producing fully qualified `QualType` names, transformed fully qualified `QualType`s, and fully qualified declared contexts. Inputs are `QualType`, `ASTContext`, and `PrintingPolicy`, with an option to force `::` global qualification. Comments document intentional minimal desugaring and naming limitations around locals, shadowing, and `using` declarations. Integration role is source-facing tooling, diagnostics, and refactoring support where stable printable type names matter.

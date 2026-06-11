# Research: sources/llvm-project/clang/include/clang/AST/Randstruct.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/Randstruct.h`
Tiny interface for structure field layout randomization under `clang::randstruct`. `randomizeStructureLayout` takes `ASTContext`, a `RecordDecl*`, and outputs final field ordering into `SmallVectorImpl<Decl*>`. This is layout-affecting, so it sits near ABI-relevant AST code even though the algorithm is elsewhere. Risk is obvious from the API: any misuse changes physical record layout.

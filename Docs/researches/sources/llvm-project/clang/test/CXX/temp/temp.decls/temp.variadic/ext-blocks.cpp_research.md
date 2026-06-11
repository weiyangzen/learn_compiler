# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/ext-blocks.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/ext-blocks.cpp`
Purpose: verifies Clang Blocks support when parameter packs appear in block bodies, block parameter lists, and block invocations under `-fblocks`. `f0` / `f1` / `f2` / `f3` test legal pack use, while `PR9953` deliberately leaves `block_args` unexpanded to check the diagnostic; integration is directly in Clang’s parser/Sema interaction for the Blocks extension.

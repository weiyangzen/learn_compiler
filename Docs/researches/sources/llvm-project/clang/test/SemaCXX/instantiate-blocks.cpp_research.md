# Research: sources/llvm-project/clang/test/SemaCXX/instantiate-blocks.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/instantiate-blocks.cpp`
Purpose: tests template instantiation inside Clang blocks, including capture mutability and block return type deduction conflicts. Symbols/config: templates `foo` and `noret`, `__block` storage, block literals returning `t`/`r`, and namespace `rdar41200624::S`. Dependencies/integration: combines templates with the blocks extension, which has its own capture and return-deduction rules. Risks/study: the first function is mainly about needing `__block` for mutation inside a block, even when types are template parameters.

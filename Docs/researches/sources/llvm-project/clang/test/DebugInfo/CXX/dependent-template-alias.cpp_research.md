# Research: sources/llvm-project/clang/test/DebugInfo/CXX/dependent-template-alias.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/dependent-template-alias.cpp`
Purpose: checks debug emission for a dependent template alias resolved inside a class typedef and then used as a member type. Key symbols are alias `A`, `S<I>::AA`, member `aa`, and global `S<0> s`. Study note: this ensures alias identity survives dependency resolution.

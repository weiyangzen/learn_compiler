# Research: sources/llvm-project/clang/test/DebugInfo/CXX/defaulted-template-alias.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/defaulted-template-alias.cpp`
Purpose: checks `-gtemplate-alias` emits a `DW_TAG_template_alias` even when alias parameters have defaults, though only the explicitly bound arg is currently described. Key symbols are alias `A`, base types `X`/`Y`, and global `A<int> a`. Risk: the FIXME documents missing defaulted-arg metadata rather than treating it as a failure.

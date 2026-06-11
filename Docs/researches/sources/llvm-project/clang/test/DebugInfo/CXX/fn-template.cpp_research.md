# Research: sources/llvm-project/clang/test/DebugInfo/CXX/fn-template.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/fn-template.cpp`
Purpose: ensures function-template instantiation debug info carries template parameter metadata and instantiated record names. Key symbols are `XF<T>`, `fx(XF<T>)`, and explicit instantiation `template int fx(XF<int>);`. Integration is template-type parameter emission in DI.

# Research: sources/llvm-project/clang/test/DebugInfo/CXX/global-ctor-dtor.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/global-ctor-dtor.cpp`
Purpose: checks debug info for compiler-generated global/static ctor-dtor helpers across Itanium, Apple kext, and MSVC. Key symbols are globals `glob`, `array`, local static `stat`, template static data member `FooTpl<T>::sdm_tpl<U>`, and many artificial helper names. Integration is ABI-specific helper naming plus artificial `DISubprogram` emission.

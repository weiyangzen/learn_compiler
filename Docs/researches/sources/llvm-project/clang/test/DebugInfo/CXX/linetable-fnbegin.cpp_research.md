# Research: sources/llvm-project/clang/test/DebugInfo/CXX/linetable-fnbegin.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/linetable-fnbegin.cpp`
Verifies that template member function `Foo<T>::bar` gets its `DISubprogram.file` and return `DILocation` from the out-of-line definition in `template.hpp`, not the declaration header. This is a source-file ownership test for function-begin debug info, and the main risk is header/definition mixups creating bad breakpoint files or extra lexical blocks.

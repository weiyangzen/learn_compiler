# Research: sources/llvm-project/clang/test/DebugInfo/CXX/debug-info.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/debug-info.cpp`
Purpose: wide regression set for incomplete arrays, namespaces, pointer-to-members, friend templates, local vars, virtual bases, forward declarations, and function parameter debug info across Linux/MSVC. Key symbols include `Identity`, `A<int>`, `pr14763::foo`, `pr9608::incomplete`, `pr16214::a/b`, and many `CHECK` anchors. Study note: this is another “kitchen sink” DI file with multiple historically buggy interactions.

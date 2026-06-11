# Research: sources/llvm-project/clang/test/SemaTemplate/enum-forward.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/enum-forward.cpp`
Purpose: checks Microsoft-compat mode acceptance of a forward-declared enum type member inside a class template. Key symbol is `X<T>::E *e`; integration depends on `-fms-compatibility`, with risk in dialect-specific acceptance of enum forward references.

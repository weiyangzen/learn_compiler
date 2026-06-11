# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ms-abi.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-abi.cpp`
Validates assorted MS ABI CodeView-facing type metadata for `Foo`: nested type naming, vshape/vptr emission, virtual method descriptors with indices, static member function flags, and optional `CodeViewGHash` module flag. It integrates Clang’s CodeView metadata builder with MS ABI class layout rules; risk is incorrect identifiers, member ordering, or virtual/static annotations.

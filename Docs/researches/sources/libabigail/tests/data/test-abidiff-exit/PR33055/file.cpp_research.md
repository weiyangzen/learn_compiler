# Research: sources/libabigail/tests/data/test-abidiff-exit/PR33055/file.cpp

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR33055/file.cpp`
Single-source C++ ABI fixture where `NEW_VERSION` adds pure virtual `Interface::someNewMethod()` and a corresponding `PublicImplementation::someNewMethod()`. Dependencies are only the compiler and the macro from the Makefile. Integration role: test vtable/interface growth and pImpl-adjacent ABI effects from adding virtual API.

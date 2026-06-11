# Research: sources/llvm-project/clang/test/DebugInfo/CXX/local-structor-linkage-names.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/local-structor-linkage-names.cpp`
Confirms function-local constructors/destructors do not get unified declaration linkage names even when `-gstructor-decl-linkage-names` is enabled. The focal symbols are the local class `Local` inside `HasNestedCtor::HasNestedCtor`; risk is treating local structors like ABI-global ones and emitting misleading `linkageName` metadata.

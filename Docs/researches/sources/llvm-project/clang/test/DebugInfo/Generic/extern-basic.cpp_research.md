# Research: sources/llvm-project/clang/test/DebugInfo/Generic/extern-basic.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-basic.cpp`
Purpose: C++ variant validating extern templated global emission in namespace scope. Important symbols are `foo::S<char>`, extern `s`, namespace metadata, member `x`, and template parameter metadata. Integration covers instantiated template types plus extern global declarations; risk is template debug naming/identifier drift.

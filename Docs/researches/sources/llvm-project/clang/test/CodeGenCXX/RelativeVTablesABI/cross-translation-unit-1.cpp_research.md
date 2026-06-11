# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/cross-translation-unit-1.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/cross-translation-unit-1.cpp`
First half of a cross-TU relative-vtable scenario; this TU defines `A::foo()` and manifests `A`’s vtable. Integration role is ensuring the local vtable layout references both `foo` and externally-defined `bar` correctly through relative offsets.

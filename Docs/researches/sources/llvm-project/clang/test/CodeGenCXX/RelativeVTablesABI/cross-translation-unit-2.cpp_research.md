# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/cross-translation-unit-2.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/cross-translation-unit-2.cpp`
Second half of the cross-TU case; this TU defines `A::bar()` and `B::foo()` and manifests `B`’s vtable. Integration role is cross-TU relative offset formation when base and override methods are defined in different modules.

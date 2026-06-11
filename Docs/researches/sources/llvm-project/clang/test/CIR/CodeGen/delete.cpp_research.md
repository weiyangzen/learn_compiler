# Research: sources/llvm-project/clang/test/CIR/CodeGen/delete.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/delete.cpp`
Single-object delete coverage: class-specific sized delete, delete inside a destructor (`Container::~Container()`), and virtual deleting-destructor dispatch. Key study points are cleanup ordering (destroy then deallocate), selection of `_ZdlPvm`, and vtable slot `1` for virtual deletion; risk is mostly around cleanup-scope construction and precise delete-function choice.

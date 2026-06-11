# Research: sources/llvm-project/clang/test/CodeGenCXX/dllimport-memptr-global.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-memptr-global.cpp`
Purpose: tests global initialization of member-function pointers to methods of `dllimport` classes under the MSVC member-pointer representation rules. Non-virtual member pointers require dynamic initialization and trigger `-Wglobal-constructors`; virtual member pointers can be statically initialized with thunk symbols.

Important symbols are imported classes `Single`, `Multi`, `Virtual`, `General`, global member-pointer variables like `mp_single_nv`, and synthesized init functions such as `??__Emp_single_nv@@YAXXZ`. Dependencies are MS ABI member-pointer layouts, including the forced “general memptr model” via `static_assert(sizeof(void (General::*)()) == 16)`. Integration role: covers a codegen path where import attributes intersect with complex constant-vs-dynamic initialization logic. Risk/study note: this is both Sema and IR coverage; representation size changes or member-pointer lowering changes will alter both warnings and global layout.

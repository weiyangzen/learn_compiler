# Research: sources/llvm-project/clang/test/CodeGen/attr-weakref2.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-weakref2.c`
Purpose: analogous `weakref` coverage for variables instead of functions. Symbols `test1_f`..`test6_g` and consumers `test*_h/foo` show when the target global is `extern_weak`, external, or fully defined. Integration is ELF global reference lowering; low-to-moderate risk because storage class and declaration order both matter.

# Research: sources/llvm-project/clang/test/Sema/pragma-pack-6.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-pack-6.c`
Covers pack handling across forward declarations and later tag definitions. `struct X` is defined while `pack(2)` is active, `struct Y` after reset, and `__alignof` asserts the captured alignment. Integration role is making sure pack state is applied at definition time, not declaration time.

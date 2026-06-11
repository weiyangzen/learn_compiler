# Research: sources/llvm-project/clang/test/Sema/builtin-returnaddress.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-returnaddress.c`
Purpose: warning test for unsafe nonzero arguments to `__builtin_return_address` and `__builtin_frame_address`, including a C++ template instantiation case. Symbols `a`-`d`, `RA`, and `foo` cover direct and templated calls. Integration role: keeps the frame-address warning policy consistent without banning the builtin outright.

# Research: sources/llvm-project/clang/test/Sema/builtin-redecl.cpp

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-redecl.cpp`
Purpose: checks which builtins may be redeclared. Library builtins like `exit` are OK, but hard builtins `__builtin_va_copy` and `__builtin_va_end` are not; `__builtin_assume_aligned` is explicitly redeclared with the expected compatible type, and `__va_start` is declared too. Integration role: protects the boundary between builtin identifiers with overridable library linkage and fixed compiler intrinsics.

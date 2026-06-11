# Research: sources/llvm-project/clang/test/Sema/builtin-allow-runtime-check.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-allow-runtime-check.c`
Purpose: tests `__builtin_allow_runtime_check` arity, string-literal requirement, and integer return type. `main` exercises too few/many args, non-literal arguments, successful literal uses, and an invalid assignment to `const char *`. Integration role: protects strict frontend-only contract for a control builtin.

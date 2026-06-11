# Research: sources/llvm-project/clang/test/CodeGen/constructor-attribute.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/constructor-attribute.c`
- Purpose: tests `constructor`/`destructor` attributes, priority ordering, synthesized init wrappers, and registration strategy differences between plain dtors, `atexit`, and `__cxa_atexit`.
- Important symbols/configuration: functions `A`-`G`, user-defined `__GLOBAL_init_789(int)`, and checks on `@llvm.global_ctors`, absence/presence of `@llvm.global_dtors`, generated `__GLOBAL_init_*` wrappers, and debug info under `-debug-info-kind=line-tables-only`.
- Dependencies/integration/risk/study notes: integrates Clang attribute lowering, target runtime policy flags (`-fregister-global-dtors-with-atexit`, `-fno-use-cxa-atexit`), constructor priority naming, and Mach-O section placement; high-value study file for startup/teardown ABI mechanics.

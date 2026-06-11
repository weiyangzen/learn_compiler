# Research: sources/llvm-project/clang/test/CodeGenCXX/visibility-ms-compat.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-ms-compat.cpp`
Purpose: model the driver behavior of `-fvisibility-ms-compat` via `-fvisibility=hidden -ftype-visibility=default`. `test0`-`test5` show member function visibility can remain hidden while RTTI/typeinfo for default-visible types stays default, especially for templates and explicitly hidden/default classes. Integration role is matching MSVC-ish symbol exposure semantics on non-Windows targets.

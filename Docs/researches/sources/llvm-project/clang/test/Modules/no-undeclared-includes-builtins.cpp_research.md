# Research: sources/llvm-project/clang/test/Modules/no-undeclared-includes-builtins.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/no-undeclared-includes-builtins.cpp`
Purpose/role: checks `[no_undeclared_headers]` modules may still include builtin headers even if another module claims wrappers for them. Important symbols/configuration: `-fbuiltin-headers-in-system-modules`, includes `<stddef.h>`, and expects no diagnostics. Dependencies/integration: `%S/Inputs/no-undeclared-includes-builtins/libcxx` and `glibc` emulate overlapping standard-library modularization. Risks/study notes: important for real libc/libc++ coexistence.

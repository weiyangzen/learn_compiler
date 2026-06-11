# Research: sources/llvm-project/clang/test/Modules/Wsystem-headers-in-module.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Wsystem-headers-in-module.c`
Purpose: ensures `-Wsystem-headers-in-module=sys_mod` reports warnings only from the named system module, not other system modules/headers. Key config: system module map with `sys_mod`, `other_sys_mod`, `dependent_sys_mod`. Role: diagnostic filtering regression. Risk: exact warning routing is the focus.

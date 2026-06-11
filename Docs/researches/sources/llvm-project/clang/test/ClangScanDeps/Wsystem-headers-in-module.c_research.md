# Research: sources/llvm-project/clang/test/ClangScanDeps/Wsystem-headers-in-module.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Wsystem-headers-in-module.c`
End-to-end split-file test for `-Wsystem-headers-in-module=sys_mod`. Embedded module maps, system headers, and `FileCheck` verify that diagnostics appear only for the named system module (`sys_mod.h`) and not for other system modules/headers when using explicit modules.

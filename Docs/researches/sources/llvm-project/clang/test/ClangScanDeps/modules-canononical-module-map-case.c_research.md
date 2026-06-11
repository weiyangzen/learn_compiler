# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-canononical-module-map-case.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-canononical-module-map-case.c`
Case/canonicalization regression with VFS overlays and framework modules. `tu.m` imports `<fw/One.h>` through a case-insensitive overlay, and the test verifies scan-deps reports the canonical module map path spelling `FW.framework/Modules/module.modulemap` and proper framework link metadata.

# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-implementation-module-map.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-implementation-module-map.c`
Lit regression for `clang-scan-deps` when a TU is compiled as implementation of a private framework module via `-fmodule-name=FWPrivate`. The key configuration is the split framework with `module.modulemap` and `module.private.modulemap`; the check ensures the scan emits the private module map in `-fmodule-map-file`, records the TU/private modulemap as `file-deps`, and does not get confused by the warning-triggering private module name.

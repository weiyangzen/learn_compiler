# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-has-include-umbrella-header.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-has-include-umbrella-header.c`
Regression for framework private-header visibility after a module uses `__has_include(<FW/B.h>)`. The scan must still treat later importer-side `<FW/B.h>` includes as coming from module `FW_Private`, not as textual headers, and the TU file deps should include the actual private header path.

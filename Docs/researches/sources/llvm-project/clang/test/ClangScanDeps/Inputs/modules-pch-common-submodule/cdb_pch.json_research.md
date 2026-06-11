# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-submodule/cdb_pch.json

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-submodule/cdb_pch.json`
CDB for building a PCH under modules/gmodules. The key knobs are `-x c-header`, implicit module maps, `-fmodules-cache-path`, and output to `pch.h.pch`, later consumed by separate TU scans.

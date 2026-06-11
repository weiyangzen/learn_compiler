# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/module_fmodule_name_cdb.json

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/module_fmodule_name_cdb.json`
Single-entry CDB that drives scanning with `-fmodule-name=header3`. The important interaction is `-D INCLUDE_HEADER2` plus implicit modules and dependency-file emission, letting tests verify named-module scanning without prebuilt PCM state.
